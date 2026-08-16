# Relational Databases / Postgres

## Entry point
- Ceiling located 2026-08-16. Solid: writing SQL, joins, SQLAlchemy, knows `btree` as a word.
  Correct instinct on lost update (`SET balance = balance - 30`, or locks) and correctly described
  T2 blocking on T1's row lock then re-reading the new version.
- Empty: planner/statistics (guessed "postgres does a count"), physical storage, MVCC vocabulary,
  vacuum/bloat, EXPLAIN.
- Read: not missing optimization tricks — missing the whole layer beneath SQL. Start at module 1
  and move fast; SQL fluency is not the constraint.

## Contract
- Toy or real: **toy** (per style.md). Python. Docker available — real Postgres instances are fine
  and preferred for instrumentation exercises.
- Scope steer (their words, 2026-08-16): useful at fueleo scale, not FAANG scale. Wants query
  optimization, migrations, diagnosing slow queries, index/config best practices, backup & recovery,
  avoiding concurrency issues. Does NOT want hardware-level or storage-engine-nerd depth.
- What it unlocks: look at a slow endpoint at 2000 orders/day and reason from the plan and the
  physical layout to *why*, instead of adding an index and hoping.

## Deliberately deferred
- GiST/SP-GiST/BRIN internals (GIN gets a mention in module 11 only).
- PL/pgSQL, extension authoring, Postgres C source.
- HA/failover orchestration, Patroni-class tooling (basic backup/PITR IS covered — module 8).
- Distributed SQL: Citus, sharding frameworks, CockroachDB.
- OLAP/columnar — wrong shape for their workload.
- Buffer manager / disk internals beyond what `EXPLAIN (BUFFERS)` and `shared_buffers` need
  (cut per their scope steer).

## Modules
*(depth: Pass = explain only | Working = explain+build | Anchor = all three phases)*

- [x] 1. Pages, tuples, heap files — how a row physically lives, cost of wide rows, TOAST — **Pass** *(cleared 2026-08-16)*
- [ ] 2. B-tree indexes — why B-tree not hash/binary, composite column order, index-only scans, write cost — **Anchor**
- [ ] 3. MVCC & vacuum — snapshots, dead tuples, bloat, long transactions, autovacuum — **Anchor**
- [ ] 4. Isolation levels & locking — anomalies per level, `FOR UPDATE`, deadlocks, lock queues — **Working**
- [ ] 5. Planner, statistics & EXPLAIN — cost model, cardinality estimation, join algorithms — **Anchor**
- [ ] 6. Query patterns that break at scale — N+1, OFFSET pagination, counting, bulk writes — **Working**
- [ ] 7. WAL & durability — logging, fsync, checkpoints, `synchronous_commit` tradeoffs — **Working**
- [ ] 8. Backup, PITR & recovery — logical vs physical, base backup + WAL archive, restore drills — **Working**
- [ ] 9. Schema design & zero-downtime migrations — constraints in DB vs app, safe DDL on big tables — **Working**
- [ ] 10. Connections, pooling & server config — process model, pgbouncer modes, the config knobs that matter — **Pass**
- [ ] 11. Replication, partitioning & the rest of the toolbox — replica lag, JSONB, partial indexes, `SKIP LOCKED` — **Pass**

**Order rationale:** 1–3 are physical reality; indexes, bloat and the planner are unintelligible
without pages and tuple visibility. MVCC before isolation (isolation levels are policies over
snapshots). Planner after indexes, since it chooses among them. WAL before backup, since PITR
is just WAL replay.

**Estimate:** 15–20 sessions. The three anchors are most of it.

## Revisit deeper
- **Free Space Map / fillfactor** (from module 1) — mentioned as "the thing that finds a page with
  room", never opened. Worth returning to inside module 3, since FSM accuracy is what makes vacuum
  actually reclaim anything, and fillfactor is the lever for HOT updates.
- **Alignment padding and column order** (module 1) — stated as a fact, never worked through.
  Worth ~15 minutes in module 9 (schema design) where "reorder your columns and the table shrinks
  8%" is a real, cheap win at their table sizes.
- **TOAST compression** (module 1) — that pglz/LZ4 runs before out-of-lining was skipped entirely.
  Only worth returning to if they hit a genuinely wide-column workload.

## Map revisions
- 2026-08-16 — initial map (11 modules) revised same session after their scope steer: backup/PITR
  promoted from deferred to its own Working module; query-patterns promoted Pass → Working (their
  stated #1 priority); server config folded into module 10; buffer manager / hardware depth cut.
