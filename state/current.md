# Current

- Topic: Relational Databases / Postgres
- Map: `state/topics/postgres.md`
- Active module: 1 — Pages, tuples, heap files (cleared) → next session opens module 2, B-tree indexes
- Module depth: 1 = Pass (done). 2 = Anchor.
- Phase: module 2 starts at Phase 1 (Explain)

## Carried forward into later modules
- Already met (informally, from their own questions — don't re-teach from zero):
  xmin/xmax, dead tuples, why old versions survive until vacuum, bloat as an I/O problem,
  ctid instability, write amplification across indexes, HOT named but not explained.
  Module 3 should start from "you already know why the corpse is there" and go to autovacuum,
  the xmin horizon, and long-running transactions.
- They asked mid-session to stay inside the current module rather than follow the thread.
  Respect that — park interesting tangents in the map, don't chase them.

## Shaky
- Cost/tradeoff half of a question — twice today they answered "what would you do" and skipped
  "what does it cost". Keep splitting the question and making them answer the second half.
- Quantifying I/O. Says "slightly slower" where the real answer was ~200 extra random reads.
  Push for numbers, not adjectives.
- Never seen `EXPLAIN` output. Homework is their first contact with it — don't assume it reads
  as anything but noise yet.

## Open assignment
Docker Postgres. Two 200k-row tables, `notes text` averaging ~500 bytes:
`orders_a` default, `orders_b` `WITH (toast_tuple_target = 128)`.
**Write predictions first**, then measure: `pg_relation_size()` of each main table, each toast
table size (via `pg_class.reltoastrelid`), `EXPLAIN ANALYZE` of a `count(*)` with a date filter,
and `EXPLAIN ANALYZE SELECT id, left(notes,50) ... LIMIT 50`. Plus `SELECT ctid, id ... LIMIT 5`.
Bring predictions *and* actuals — the divergence is the point.
