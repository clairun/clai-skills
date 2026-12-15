---
name: "Databases"
description: "Use when designing or reviewing schema changes, data migrations and recovery under concurrent traffic."
---
# Databases

## Read the runner and measure the work

Check when migrations run, transaction boundaries per file or batch, retries and failure state, including dirty versions.
Identify old and new readers and writers. Keep both working through deployment and rollback.
With authorized read-only production access, measure table and index sizes, row counts and long transactions.
Check whether validated constraints already prove a condition such as non-null values.
Estimate exclusive lock duration and label measured values separately from extrapolations.

## Write a lock plan for both directions

1. List statements in order, every affected table, lock mode and release point. Verify modes in the installed version's docs.
2. Trace concurrent transactions including foreign keys both ways, key checks, cascades, triggers and partitions.
   In PostgreSQL inspect `pg_constraint` with `contype = 'f'` and `pg_trigger`. Confirm actual locks with `pg_locks`
   while holding each conflicting application operation open in an isolated database.
3. Compare acquisition orders. A parent delete may lock parent then child while a child insert locks child then parent.
   A stronger lock requested later can deadlock even with a reader that then writes.
4. Prefer separate transactions per table where safe. Otherwise acquire required locks at full strength up front in the
   least conflicting order. Keep unavoidable multi-table statements short. Split slow work from exclusive locks.
5. Bound each wait. A queued exclusive request can stall later readers. A waiting plain `CREATE INDEX` can block writes. PostgreSQL `lock_timeout` limits each acquisition,
   not hold time. A value below `deadlock_timeout` can make the migration yield first, depending on how long other transactions have waited.
   A deadlock can abort a user request. Make timeout recovery and retry safe.

## Reduce disruption and prove recovery

- In PostgreSQL consider `ADD FOREIGN KEY ... NOT VALID` (still locks both tables), then `VALIDATE CONSTRAINT`
  separately (SHARE UPDATE EXCLUSIVE on child, ROW SHARE on parent). Check the runner permits separate commits.
- `CREATE INDEX CONCURRENTLY` must run outside a transaction block and can leave an invalid index. Plan cleanup.
- Batch backfills with commits between batches. Match application row order and verify restart after partial progress.
- Run up and down through the real runner against an isolated production-like schema and scale.
  For each conflict or upgrade, hold the first application step, start migration, then issue the next application step.
  Repeat with operations in a loop as a smoke test. A single held lock tests only timeout.
- Record schemas before and after, data integrity, runner state after each failure and exact recovery steps,
  including version and flags. Identify irreversible changes and how to recover forward.
