---
title: "Optimistic Locking in Postgres with a Version Column (Node.js)"
subtitle: "How to stop two requests from silently overwriting each other, without holding a lock while a user stares at a form."
tags: [databases, postgres, nodejs, concurrency, backend]
---

Two people open the same invoice in your admin panel. One fixes the billing address, the other changes the due date. Both hit save. Whoever clicks second wins, and the first person's edit quietly vanishes. No error, no log line, just a support ticket three days later that says "my change disappeared" and nobody believes it.

That's the lost update problem, and optimistic locking in Postgres with a version column is the cheapest fix I know. I've leaned on it in billing-style systems where records get touched by humans, background jobs and webhooks, all at roughly the same time (because of course they do).

## Why plain UPDATE isn't enough

The classic read-modify-write looks harmless:

```typescript
const invoice = await db.query("SELECT * FROM invoices WHERE id = $1", [id]);
// ...user edits stuff, or your code computes something, for a while...
await db.query(
  "UPDATE invoices SET due_date = $1, address = $2 WHERE id = $3",
  [newDueDate, invoice.rows[0].address, id]
);
```

See the problem? That UPDATE writes the address it read earlier. If someone else changed the address in between, you just stomped it with the old value. Postgres did exactly what you asked. It's not a bug in the database, it's a bug in the story we told it.

You've got two broad options. Pessimistic locking (`SELECT ... FOR UPDATE`) grabs a row lock and makes everyone else wait. Optimistic locking assumes collisions are rare, lets everyone proceed, and only checks at write time whether somebody beat you to it.

## The version column trick

Add an integer column that increments on every write:

```sql
ALTER TABLE invoices ADD COLUMN version integer NOT NULL DEFAULT 1;
```

Now every update says "only apply this if the row is still the version I read":

```sql
UPDATE invoices
SET due_date = $1,
    address = $2,
    version = version + 1
WHERE id = $3 AND version = $4;
```

If the row changed since you read it, `version` no longer matches, the WHERE clause finds nothing, and the update touches zero rows. That zero is your signal. You don't need any special Postgres feature for this, just a WHERE clause and the discipline to check the row count.

Here's the Node.js side with `pg`:

```typescript
import { Pool } from "pg";

const pool = new Pool();

class StaleVersionError extends Error {
  constructor(public id: string) {
    super(`Invoice ${id} was modified by someone else`);
  }
}

async function updateInvoice(
  id: string,
  expectedVersion: number,
  changes: { dueDate: string; address: string }
) {
  const result = await pool.query(
    `UPDATE invoices
     SET due_date = $1, address = $2, version = version + 1
     WHERE id = $3 AND version = $4
     RETURNING *`,
    [changes.dueDate, changes.address, id, expectedVersion]
  );

  if (result.rowCount === 0) {
    throw new StaleVersionError(id);
  }
  return result.rows[0];
}
```

The part people forget: the version has to travel with the data. Your API returns it on read, the client sends it back on write. If you read the version fresh inside the update handler, you've defeated the entire point, because you'd always match. (Ask me how I know. Actually don't.)

## What to do on a conflict

A zero-row update is ambiguous, by the way. It could mean "stale version" or "row doesn't exist". If you care about the difference, and you probably do for an API, do a follow-up check:

```typescript
if (result.rowCount === 0) {
  const exists = await pool.query("SELECT 1 FROM invoices WHERE id = $1", [id]);
  throw exists.rowCount ? new StaleVersionError(id) : new NotFoundError(id);
}
```

Then map `StaleVersionError` to HTTP 409 Conflict. There's also 412 Precondition Failed if you use `If-Match` with an ETag, which is the textbook way to do this over HTTP. I'd probably just use a `version` field in the JSON body for internal APIs and save the ETag ceremony for public ones. Your mileage may vary.

What the client does with a 409 is a product decision, not a database one. Options I've seen:

- Show the user "this changed while you were editing" and let them reload.
- Auto-retry if the changes don't overlap (merge field by field).
- For background jobs, re-read, recompute, try again.

That last one deserves a loop:

```typescript
async function withRetry<T>(fn: () => Promise<T>, attempts = 3): Promise<T> {
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      if (!(err instanceof StaleVersionError) || i === attempts - 1) throw err;
    }
  }
  throw new Error("unreachable");
}
```

Make sure `fn` re-reads the row each time. Retrying with the same stale version is just failing three times with extra steps.

## When I'd pick pessimistic locking instead

Optimistic locking is lowkey great, but it isn't free. If a row is a hot spot, say a counter or a balance that fifty workers hammer constantly, most attempts will conflict and you'll spend all your time retrying. That's the moment to switch:

```sql
BEGIN;
SELECT balance FROM wallets WHERE id = $1 FOR UPDATE;
-- compute
UPDATE wallets SET balance = $2 WHERE id = $1;
COMMIT;
```

Rough rule of thumb: optimistic when collisions are rare and the "think time" is long (humans, multi-step flows, anything that spans an HTTP round trip). Pessimistic when collisions are common and the critical section is short and lives inside one transaction. And for plain counters, skip both and use `SET balance = balance + $1`, which is atomic on its own.

Please don't hold a `FOR UPDATE` lock while waiting on a human. That's how you get a row that's locked because someone went to lunch with a tab open.

## Gotchas I'd watch for

Every write path has to bump the version. If one cron job updates the table without touching `version`, it will sneak changes under everyone's optimistic checks, and the whole scheme is only as strong as its weakest writer. A trigger can enforce this if you don't trust your team (or yourself at 2am):

```sql
CREATE OR REPLACE FUNCTION bump_version() RETURNS trigger AS $$
BEGIN
  NEW.version := OLD.version + 1;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER invoices_bump_version
BEFORE UPDATE ON invoices
FOR EACH ROW EXECUTE FUNCTION bump_version();
```

With the trigger in place, drop the manual `version = version + 1` from your queries, otherwise you're doing the work twice (the trigger would overwrite it anyway, but it's confusing to read). Note the trigger doesn't do the check for you. Callers still need `AND version = $n`.

Also, an `updated_at` timestamp can stand in for a version, and plenty of people do it. I don't love it. Timestamps can collide at low resolution, and clock quirks make comparisons feel haunted. A plain integer is boring, and boring is the whole point here.

Last thing: this protects a single row. If your invariant spans several rows ("the line items must add up to the invoice total"), a version on one row won't save you. Bump the parent's version whenever children change, or go to transactions with stronger isolation. I still don't have a tidy rule for where to draw that line, and I suspect it depends on how much you trust your future self.

For tomorrow: pick one table where humans and jobs both write, add a `version` column, and make the 409 path return something useful. That's about an hour of work and one fewer "my change disappeared" ticket.
