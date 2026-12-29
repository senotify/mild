---
title: "Postgres Composite Index Column Order: How to Pick It"
subtitle: "Why (a, b) and (b, a) are not the same index, and the rules I use to choose the order before the query planner picks it for me."
tags: [databases, postgres, performance, indexes]
---

You add an index on `(status, created_at)`, the query is still slow, and you start questioning your career choices. Then someone flips the columns to `(created_at, status)` and it's suddenly fast. Same columns, same table, different outcome. This is one of those things that feels like superstition until you see how the index is actually laid out.

Let's fix that, because column order in a Postgres composite index is not a style choice. It's the whole point.

## An index is a phone book, not a bag

A B-tree index on `(a, b)` is sorted by `a` first. Within the same `a`, rows are sorted by `b`. That's it. Think of a phone book sorted by last name, then first name. Finding "Santoso, Budi" is instant. Finding every Budi regardless of last name means reading the whole book, and nobody has time for that.

So the index on `(a, b)` can efficiently answer:

- `WHERE a = 1`
- `WHERE a = 1 AND b = 2`
- `WHERE a = 1 AND b > 10`
- `WHERE a = 1 ORDER BY b`

and it's much worse at `WHERE b = 2` on its own. Postgres can still use the index for that in some cases (it'll scan the whole thing, lowkey a full index scan), but you lose the "jump straight to the right spot" property. That's the entire value of a B-tree and you just threw it away.

## The rule I actually use: equality first, range last

When I'm choosing order for a query like this:

```sql
SELECT id, amount
FROM invoices
WHERE tenant_id = $1
  AND status = 'unpaid'
  AND due_date < now()
ORDER BY due_date
LIMIT 50;
```

I put the equality columns first and the range column last:

```sql
CREATE INDEX invoices_tenant_status_due_idx
  ON invoices (tenant_id, status, due_date);
```

Why? Once Postgres hits a range condition on a column, everything after that column in the index can't narrow the scan anymore. The scan walks a contiguous slice for `tenant_id = X AND status = 'unpaid'`, and inside that slice the rows are already sorted by `due_date`. The range filter just picks where to stop, and the `ORDER BY` is free. No sort step. No "Sort Method: external merge" showing up in your plan at 2am.

Flip it to `(due_date, tenant_id, status)` and Postgres has to scan every row with `due_date < now()` across all tenants, then filter. In a multi-tenant billing table that's most of the table. The index exists, technically. It just doesn't help. (An index that exists but doesn't help is the database equivalent of a gym membership.)

## What about selectivity?

You'll hear the advice "put the most selective column first." It's not wrong, it's just incomplete, and it gets applied in places where it hurts.

Say `status` has three values and `tenant_id` has thousands. Selectivity says lead with `tenant_id`. Fine, that agrees with the equality-first rule here. But take a query that filters `status = 'unpaid'` in some places and `tenant_id = X AND status = 'unpaid'` in others. Now leading with `tenant_id` makes the first query useless, and leading with `status` makes the second one scan a huge slice.

Selectivity matters when you're choosing between two equality columns and only one query shape exists. When there are several query shapes, the question changes: which prefix do most of my queries share? I'd rather have an index that's decent for five queries than perfect for one and useless for four.

## Check your work, don't trust vibes

Don't guess. Run the thing:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, amount
FROM invoices
WHERE tenant_id = 42
  AND status = 'unpaid'
  AND due_date < now()
ORDER BY due_date
LIMIT 50;
```

What I look for: an `Index Scan` (or `Index Only Scan`) using the index I expect, no separate `Sort` node, and `Buffers: shared hit` numbers that are small. If you see `Index Cond` listing only the first column and the rest under `Filter`, that's the planner telling you the later columns aren't helping narrow the scan. Look at "Rows Removed by Filter" too. Large numbers there mean you're reading far more than you return.

One more thing to know: on Postgres 18 and newer, there's a feature called skip scan that can make an index on `(a, b)` useful for `WHERE b = 2` when `a` has few distinct values. It's a nice safety net. I wouldn't design around it, because it only pays off when the leading column has low cardinality, and "it works if the data looks a certain way" is how you get surprise regressions six months later.

## Include columns and the covering index trick

If your query only needs a couple of extra columns, `INCLUDE` lets you stuff them into the index leaf pages without making them part of the sort order:

```sql
CREATE INDEX invoices_tenant_status_due_idx
  ON invoices (tenant_id, status, due_date)
  INCLUDE (amount);
```

Now the query above can be answered with an index-only scan, so Postgres never touches the table heap (as long as the visibility map is reasonably up to date, so autovacuum needs to be doing its job). The catch is index size. Every included column makes the index fatter, writes slower, and your cache hit rate a bit worse. I use this for hot, narrow queries and nowhere else.

## Ordering and direction

If your query orders by two columns in mixed directions, the index has to match:

```sql
-- query
ORDER BY tenant_id ASC, created_at DESC

-- index that can serve it without a sort
CREATE INDEX events_tenant_created_idx
  ON events (tenant_id ASC, created_at DESC);
```

For a single column, Postgres can scan a B-tree backwards, so `created_at DESC` alone doesn't need a special index. For mixed directions across columns, it does. I forget this one roughly every other quarter.

## The cost nobody puts in the PR description

Every index you add is a tax on every `INSERT`, `UPDATE` that touches those columns, and `VACUUM`. I've seen tables with eleven indexes where three were clones of each other with columns shuffled, added by different people at different times, each one solving the exact same slow query in a slightly different panic. If you have an index on `(a)` and another on `(a, b)`, the first is almost certainly redundant, because the second serves every query the first does.

You can find unused ones with `pg_stat_user_indexes`:

```sql
SELECT relname, indexrelname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

Be careful, though. Stats reset on restart or failover in some setups, and an index used only by the monthly report will look dead for 29 days a month. Check how long the stats have been collecting before you drop anything. Dropping an index at 4pm on a Friday because a query said it was unused is a bold lifestyle choice.

## So what do I do

Write down the three or four most important query shapes for the table. Pick the leading columns that most of them share as equality filters. Put range and sort columns last. Run `EXPLAIN (ANALYZE, BUFFERS)` against production-sized data, not your 200-row dev database where everything is fast and nothing is true.

And if two orderings both look fine, I'd go with the one that serves more query shapes, even if it's a bit less perfect for the loudest one. I still don't have a clean answer for tables where the query patterns change every sprint. If you do, please tell me.
