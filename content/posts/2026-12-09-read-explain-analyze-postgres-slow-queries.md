---
title: "How to Read EXPLAIN ANALYZE in Postgres Slow Queries"
subtitle: "A practical walkthrough of the five things I look at first when a Postgres query is slow, and the traps that make plans lie to you."
tags: [databases, postgres, performance, sql]
---

Every team has the query. The one that was fine in staging, fine for six months, and then one Tuesday it starts taking 40 seconds and someone says "can you look at it?" You run `EXPLAIN ANALYZE`, a wall of indented text appears, and you nod slowly like you understand it. Ngl, I did that for years.

Reading a Postgres plan is not that hard once you know which five or six things matter. Most of the output is noise on any given day. Here's how I read it when I need to fix a slow query, not just admire it.

## EXPLAIN vs EXPLAIN ANALYZE

Plain `EXPLAIN` shows what the planner *thinks* will happen. It doesn't run the query. `EXPLAIN ANALYZE` actually executes it and reports what really happened. The gap between those two is where most bugs hide.

One warning: `EXPLAIN ANALYZE` runs the statement for real. On a `SELECT` that's fine. On an `UPDATE` or `DELETE` it will modify your data. Wrap it in a transaction and roll back:

```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS)
UPDATE invoices SET status = 'void' WHERE customer_id = 42;
ROLLBACK;
```

I've seen someone learn this lesson on a production table. It was not a fun standup.

I always add `BUFFERS` too. It tells you how many pages came from cache versus disk, and that's often the real story behind "why is this slow only sometimes".

## Read it inside out

A plan is a tree. The most indented nodes run first, and their results feed the node above. So start at the deepest line and work up. Reading top to bottom is how you end up blaming the final `Sort` for something a scan did three levels down.

Here's a trimmed example:

```text
Sort  (cost=18250.12..18262.40 rows=4912 width=64) (actual time=912.4..913.1 rows=5120 loops=1)
  Sort Key: created_at DESC
  ->  Seq Scan on invoices  (cost=0.00..17950.00 rows=4912 width=64) (actual time=0.02..880.5 rows=5120 loops=1)
        Filter: (customer_id = 42)
        Rows Removed by Filter: 2394880
        Buffers: shared hit=1200 read=14300
Planning Time: 0.3 ms
Execution Time: 913.6 ms
```

Look at the `Seq Scan`. It read about 2.4 million rows to return 5,120 of them. That `Rows Removed by Filter` line is the loudest alarm in the whole plan. The database walked the entire table to find one customer's rows.

## The five things I check

**1. Estimated rows vs actual rows.** Each node shows `rows=` in the cost part (the guess) and `rows=` in the actual part (reality). If they differ by 10x or more, the planner is making decisions with bad information. Everything downstream, join order, join type, whether to use an index, is built on that guess. Bad estimates are the root cause of a big share of slow-query mysteries. Running `ANALYZE tablename` to refresh statistics fixes more than you'd expect, lowkey embarrassing how often.

**2. Rows Removed by Filter.** A huge number here means you're scanning far more than you return. That's an index waiting to be born (or a partial index, if the filter is always the same shape).

**3. Loops.** The actual time and rows on a node are *per loop*. A nested loop that runs 50,000 times with `actual time=0.05` looks cheap until you multiply: that's 2.5 seconds. People miss this constantly. Multiply by `loops` before you decide a node is fast.

**4. Buffers read vs hit.** `shared hit` is served from memory. `read` came from disk (or the OS cache). A query that's fast on the second run and slow on the first is usually a cache story, not a plan story.

**5. Which node actually eats the time.** The times are cumulative, so a parent includes its children. Subtract the child from the parent to see what that node itself cost. The hotspot is often one level lower than where your eyes landed.

## Seq Scan is not always the villain

Everyone learns "sequential scan bad, index scan good" and then over-applies it. If your query returns a big chunk of the table, say 20% of rows, a sequential scan is often *faster* than bouncing through an index. Random reads cost more than sequential ones.

So a `Seq Scan` on a tiny table is fine. A `Seq Scan` that throws away 99.8% of what it reads is the problem. Look at the ratio, not the node name.

Same energy for the "Postgres ignores my index" panic. Sometimes it ignores the index because the index is wrong for the query, sometimes because the table is small, sometimes because the estimate is off. Check the estimate first.

## Fixing the example

For the plan above, a composite index that matches both the filter and the sort:

```sql
CREATE INDEX CONCURRENTLY idx_invoices_customer_created
  ON invoices (customer_id, created_at DESC);
```

`CONCURRENTLY` matters on a live table: a plain `CREATE INDEX` blocks writes while it builds. It's slower and can't run inside a transaction block, but your on-call self will thank you.

After the index, the plan becomes something like an `Index Scan` that reads about 5,000 rows, no separate `Sort` node because the index already returns rows in order, and execution time in single-digit milliseconds. I'm not going to quote exact numbers since they depend entirely on your data, but the shape of the improvement is the point: scan shrinks, sort disappears.

## Traps that make plans lie

A few things have burned me or people I've worked with:

- **Testing on tiny data.** The planner picks different strategies at different sizes. A plan on 1,000 rows in your dev database tells you almost nothing about 100 million rows in production.
- **Stale statistics.** After a big import or bulk delete, run `ANALYZE`. Autovacuum usually handles it, but "usually" is doing a lot of work in that sentence.
- **Parameters.** A query with a hardcoded value can plan differently from the same query as a prepared statement with a parameter. If the slow one comes from your app, try to reproduce it with the same shape.
- **Correlated columns.** Postgres assumes columns are independent by default. If `city` and `postal_code` always go together, the estimate for filtering on both will be too low. Extended statistics (`CREATE STATISTICS`) exist for exactly this, though I'll admit I reach for them less often than I should.

## A routine that works

When someone drops a slow query on me, I do roughly this. Run `EXPLAIN (ANALYZE, BUFFERS)`. Find the deepest node with the biggest actual time (times loops). Compare estimated and actual rows there. Check for a huge `Rows Removed by Filter`. Then decide: missing index, bad statistics, or a query that needs rewriting.

Most of the time it's one of those three, and it takes ten minutes, not a heroic evening. The plan looks scary mostly because nobody ever sat down and read one slowly.

Next time a query is slow, paste the plan into a scratch file and just find the estimate-versus-actual mismatch. That one habit will carry you further than any amount of index folklore.
