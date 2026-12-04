# Solid Queue performance (large tables)

Use when a Rails app has the Tramway `:solid_queue` plugin (`/jobs`) or any dashboard over Solid Queue tables, and the
page is slow, times out (gateway timeout / 504) or shows "Too much data to show". Requires Tramway 5.0.1+.

## What Tramway already does (do not reimplement in the host app)

- Status counters stop at 10 000 ("10 000+") and are cached for 15 s.
- Jobs list uses keyset pagination (`before_id` / `after_id`), prefix-only search, no `DISTINCT`, executions preloaded.
- Each section (counters, list, filter dropdowns) runs under PostgreSQL `statement_timeout` (5 s, env
  `TRAMWAY_SOLID_QUEUE_STATEMENT_TIMEOUT_MS`) and degrades on its own: a slow part shows a placeholder, the rest of the
  page still renders.

## Steps

1. Upgrade Tramway to 5.0.1 or newer (`dip bundle update tramway`).
2. Check table sizes first (in the production DB, read-only): `SELECT relname, n_live_tup FROM pg_stat_user_tables
   WHERE relname LIKE 'solid_queue_%' ORDER BY n_live_tup DESC;`
3. Add the indexes the plugin queries need (a migration; run `CREATE INDEX CONCURRENTLY` via
   `disable_ddl_transaction!` + `algorithm: :concurrently`):
   - `solid_queue_jobs (finished_at)` (use a partial index `WHERE finished_at IS NULL` if most jobs are finished),
   - `solid_queue_jobs (queue_name, id)` and `(class_name, id)`,
   - `solid_queue_jobs (active_job_id)`,
   - prefix search: `CREATE INDEX ... ON solid_queue_jobs (class_name text_pattern_ops)`,
   - confirm every `solid_queue_*_executions` table has its unique `job_id` index (Solid Queue creates it; verify).
4. Verify with `EXPLAIN (ANALYZE, BUFFERS)` on the queries; no `Seq Scan` on `solid_queue_jobs` for the default page.
5. Keep the table small: run `SolidQueue::Job.clear_finished_in_batches` on a schedule (recurring task) and set
   `config.solid_queue.clear_finished_jobs_after` / `preserve_finished_jobs = false` if history is not needed.
   Millions of finished rows are the usual root cause.
6. Run `VACUUM (ANALYZE)` on the `solid_queue_*` tables after a big cleanup.
7. If counters or lists still time out, raise `TRAMWAY_SOLID_QUEUE_STATEMENT_TIMEOUT_MS` only as a last resort;
   shrinking the data and adding indexes comes first.
8. Never fix this by patching the vendored gem in the host app; report Tramway bugs against the gem.
