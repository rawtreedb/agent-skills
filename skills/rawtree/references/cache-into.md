# RawTree CACHE INTO

Use this reference with [query.md](query.md) and [performance.md](performance.md) when the same heavy read-only aggregation runs repeatedly, such as a polled dashboard or endpoint over a mostly unchanged range, or when the user asks for a lambda architecture (see [Lambda architecture](#lambda-architecture)).

`CACHE INTO` stores a `SELECT` result in a refreshable materialized view and recomputes it on a schedule. Later queries read the stored result, so answers can be stale by up to one refresh period.

```sql
SELECT ...
CACHE INTO [db.]table [EVERY interval | AFTER interval] [TTL interval [FROM LAST READ]]
[SETTINGS ...]
```

The clause follows `LIMIT` and precedes `SETTINGS`. It applies to the `SELECT` it is attached to: a top-level query, a subquery, a CTE, or one member of a `UNION`. To cache a whole `UNION`, wrap it in `SELECT * FROM (...)`.

## Contents

- [Decide whether to cache](#decide-whether-to-cache)
- [Keep request filters outside the cache](#keep-request-filters-outside-the-cache)
- [Choose refresh and TTL](#choose-refresh-and-ttl)
- [Lambda architecture](#lambda-architecture)
- [Lifecycle and reuse](#lifecycle-and-reuse)
- [Limitations and access](#limitations-and-access)
- [Operate and verify](#operate-and-verify)

## Decide Whether to Cache

Cache only when all of these hold:

- Reads per refresh interval are high. Every refresh recomputes the entire `SELECT`, so a refresh costs about one run of the original query and savings are roughly (reads per interval - 1) times that cost.
- The query scans a lot of data but returns a small aggregated result. Cache aggregates, never raw rows. Use `-State` columns only when the outer query must merge partial results that a plain column cannot combine, such as `uniq`, `avg`, or quantiles.
- Results up to one refresh period old are acceptable.

Do not cache when:

- the query runs rarely, or a refresh would take nearly as long as the tolerable staleness;
- results must be current within seconds of ingestion and the lambda architecture merge is unavailable; query the table directly instead;
- the query depends on caller-specific values such as `currentDatabase()` or `currentUser()`, or on row policies, because every reader sees the result computed with the view definer's rights;
- the query needs `WITH TOTALS` or `WITH FILL ... TO today()`.

A cached view is read in full and has no index (`ORDER BY tuple()`). Read cost grows with its row count, so a point lookup is not cheap.

Estimate before creating: run the cached `SELECT` as a plain query and check rows read and the row count of its grouped result.

## Keep Request Filters Outside the Cache

A view is reused only when its query text is identical. A request literal inside the cached `SELECT`, such as a tenant id or date range, creates one view per value. Cache the general aggregate at the finest useful grain and apply request filters in the outer query:

This example assumes `events.ts` is a `DateTime` column. If it is a `Dynamic` path, normalize it before filtering and bucketing; see [dynamic-fields.md](dynamic-fields.md).

```sql
WITH hourly_counts AS (
    SELECT
        accurateCastOrNull(event_type, 'String') AS kind,
        accurateCastOrNull(tenant_id, 'UInt64') AS tenant,
        toStartOfHour(ts) AS ts_bucket,
        count() AS bucket_count
    FROM events
    WHERE ts >= toDateTime('2026-10-11 00:00:00')
      AND ts < toDateTime('2026-11-10 00:00:00')
    GROUP BY kind, tenant, ts_bucket
    CACHE INTO events_hourly TTL 1 DAY FROM LAST READ
)
SELECT sum(bucket_count) AS bucket_count
FROM hourly_counts
WHERE kind = 'chat:message'
  AND tenant = 4242
  AND ts_bucket >= '2026-11-01 00:00:00'
  AND ts_bucket < '2026-11-08 00:00:00'
```

- Name the destination without a database, as `events_hourly`, and select the right database first (the interface's `database` input or setting). The hosted API and MCP reject cross-database destinations: a qualified name such as `default.events_hourly` is accepted only when its database is the selected one.
- Define casts and aliases inside the cached `SELECT`; aliases from an outer `WITH` are not visible there.
- Do not alias an expression with the name of a column it reads.
- Include every dimension that the outer query filters or groups by.
- Re-aggregate outside with a function that combines the cached columns: `sum(bucket_count)` rather than `count()`. Counts, sums, minimums, and maximums need no `-State`; use `-State` and the matching `-Merge` only for aggregates that cannot be recombined from final values.
- Close the cached window on both ends, or the cache keeps growing and every refresh rescans more history. The example caches a closed historical range, so it needs no schedule. For data that is still arriving, use an hour-aligned rolling window with a schedule, such as `WHERE ts >= toStartOfHour(now()) - INTERVAL 30 DAY` with `EVERY 1 HOUR`. `now()` is re-evaluated on each refresh, so the same view is reused. Keep the outer query's time bounds inside the cached window, because requests outside it are incomplete.
- Compare the result with the original query over the same range.

## Choose Refresh and TTL

Derive the schedule from the consumer's needs:

1. The interval must not exceed the accepted staleness. A reader can see data about one interval plus one refresh duration old.
2. Keep the interval several times longer than the refresh duration so refreshes do not dominate the cluster.
3. Do not refresh more often than the data changes.
4. Use `EVERY` for calendar-aligned reports. Use `AFTER` when only spacing matters.

| Setting | Meaning |
|---|---|
| `EVERY interval` | Refresh at points aligned to the interval (`1 DAY` means midnight). |
| `AFTER interval` | Refresh `interval` after the previous refresh ended. |
| `TTL interval` | Drop the view `interval` after creation, read or not. |
| `TTL interval FROM LAST READ` | Drop the view when unread for `interval`. |

Intervals are a positive number and a unit, such as `30 SECOND`, `5 MINUTE`, or `1 DAY`. With no schedule the result is computed once and never refreshed.

| Requirement | Suggested settings |
|---|---|
| Closed, historical data | no schedule, `TTL ... FROM LAST READ` |
| Daily report | `EVERY 1 DAY`, or `EVERY 1 HOUR` when intraday data matters |
| Dashboard tolerating a few minutes | `EVERY` or `AFTER` 1-5 `MINUTE` over a rolling window |
| Occasional or exploratory use | default TTL, no schedule or a long interval |

The default is `TTL 1 HOUR FROM LAST READ` (`query_cache_views_default_ttl`, in seconds; `0` never drops). A dropped view makes the next reader wait for a full first refresh, so use a generous TTL for caches that must always exist. With no `EVERY`, `next_refresh_time` is the next TTL check, not a recompute.

## Lambda Architecture

A lambda architecture answers a query from two parts and merges them:

1. **Precomputed part (batch):** an aggregate that is calculated ahead of time and kept up to date incrementally or on a schedule, covering data up to a known point.
2. **Recent part (speed):** the same aggregation computed over only the rows that arrived after that point and are not in the precomputed part yet.

The merged result is as fresh as the raw table, while most of the work is read from the small precomputed part. Treat a request that names this pattern, or asks for fresh results without a full scan per request, as a route to this section.

Ways to build the precomputed part, from most to least automatic:

- `CACHE INTO` with `EVERY` or `AFTER`: a refreshable materialized view that recomputes the whole `SELECT` on a schedule. Store plain columns when the aggregate recombines from final values (`sum`, `count`, `min`, `max`), and `-State` columns when it does not (`uniq`, `avg`, quantiles), so the recent part can be merged with the matching `-Merge`.
- A materialized view or projection that updates as rows are inserted, when the selected interface and table support it. Verify support in the live schema before proposing it; this reference only covers `CACHE INTO`.

Design rules that hold for any variant:

- Both parts must use the same grain, filters, and column types (aggregate state types when `-State` is used) so they can be combined with `UNION ALL` and a final re-aggregation.
- Define the boundary between the parts explicitly. Rows at or before the boundary come only from the precomputed part, and later rows only from the raw table, or results are double counted or missed.
- Use an ingestion-time column for the boundary, not the event time: event timestamps can be late or backdated.
- Assume append-only data. Updates and deletes after caching stay in the precomputed part until it is rebuilt.
- Request filters stay outside the precomputed part, as in the section above.

Current limitation with `CACHE INTO`: the boundary needs an insert-time column assigned when the row is inserted, which RawTree tables cannot have yet. Without it there is no safe boundary, so do not build the merge on event time or `now()`. Offer a plain `CACHE INTO` with a refresh interval that meets the staleness requirement, or direct queries on the raw table when results must be current. State this limitation instead of presenting an unvalidated merge query.

## Lifecycle and Reuse

| Situation | Behavior |
|---|---|
| View does not exist | The query creates it and waits for the first refresh. |
| View exists and matches | Reads the stored result; the previous result is served during a refresh. |
| Table exists with a different query or schedule | Fails with `TABLE_ALREADY_EXISTS`. |
| Refreshes keep failing | The last good result is served until `query_cache_views_max_failed_refreshes` (default 3) fail in a row, then reads error. |
| TTL expires | The view is dropped and the next execution recreates it. |

- A table is reused only when its `SELECT` (after analysis) and refresh clause match the query. To change either, use a new table name.
- Output columns need distinct names; alias duplicates such as `SELECT 1, 1`.
- `ORDER BY` inside the cached query adds a `_row` column.
- Settings in the creating query are stored in the view; later queries with other settings read the same view.
- Nested `CACHE` clauses are supported.

The first execution can take minutes on a large table and a client or MCP timeout can fire first. The timeout does not cancel the refresh. Poll `system.view_refreshes` (`status`, `progress`, `read_rows`) instead of resending, and use a long client timeout for API calls.

## Limitations and Access

- `WITH TOTALS` is unsupported, and the new analyzer must be enabled.
- `WITH FILL` bounds must be constants.
- A cached query cannot be shipped to other servers (non-`GLOBAL` subqueries on `Distributed` tables, parallel-replica subqueries); it fails with `NOT_IMPLEMENTED`. Put `CACHE` in the outer query.
- Creating a cache view is a write; run it only when authorized. Hosted `POST /v1/query` and MCP `run-query` require an admin API key or a signed-in session, and the destination must be in the selected database. With direct SQL access, creating the view requires the database's create grants.
- Readers need `SELECT` on the view only and see the definer's result. Grant it only to users allowed to see that data.
- `EXPLAIN` around `CACHE INTO` is rejected by the MCP and API (`Unsupported cached query`). Validate syntax in a development database with a plain `SELECT ... CACHE INTO`.
- The lambda architecture merge with `CACHE INTO` is blocked by the missing insert-time column; see [Lambda architecture](#lambda-architecture).

## Operate and Verify

```sql
SELECT * FROM system.view_refreshes WHERE database = 'db' AND view = 'v';
```

Use scratch names and a short `TTL ... FROM LAST READ` while experimenting.

After rollout, check `system.view_refreshes` for refresh duration against the interval (`last_success_duration_ms`), health (`status`, `failed_refreshes`, `exception`), usage (`reads`, `last_read_time`), and `ttl_seconds`. Retune by creating the view again under a new table name.

Repeated runs of an identical query get cheaper for reasons beyond this cache, even with `use_query_condition_cache = 0`. Treat repeat timings as best case: measure the first warm read and vary the literals between runs.

## Completion Check

Finish only when:

- reads per interval justify the refresh cost, and the cached `SELECT` is bounded by a coarse window;
- the cached `SELECT` has no request-specific literals and every outer filter column is in the cache;
- the refresh interval meets the staleness requirement and exceeds the refresh duration by a safe margin;
- the outer query re-aggregates correctly and matches the original query on the same range; and
- the view's status in `system.view_refreshes` is healthy.
