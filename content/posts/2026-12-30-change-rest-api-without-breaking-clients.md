---
title: "How to Change a REST API Without Breaking Clients"
subtitle: "Additive changes, the expand and contract dance, and how to find out who still calls your deprecated field before you delete it."
tags: [backend, api-design, typescript, nodejs]
---

Every API has a field that someone regrets. Maybe it's `amt` instead of `amount`. Maybe it's a string that should have been a number, or a status that returns `"Y"` and `"N"` because the original author was feeling terse. You want to fix it. Then you remember there's a mobile app from 2022 and a partner integration that nobody on your team has talked to in a year.

Changing a REST API without breaking clients is mostly boring discipline, not clever design. I've been on both sides of this (consuming third-party APIs that changed under me, and shipping changes that other teams had to absorb), and the boring approach wins every time.

## Know what actually breaks

Not every change is equal. Roughly:

Safe: adding a new optional field to a response, adding a new endpoint, adding an optional request parameter, adding a new enum value *if* clients were told to expect unknown values (more on that in a second).

Breaking: removing or renaming a field, changing a type (string to number, number to object), making an optional request field required, tightening validation, changing the meaning of an existing value, changing an error shape or status code.

That last group has a sneaky member: changing the meaning of a value without changing its shape. If `status: "active"` used to include trial accounts and now doesn't, no schema diff will catch it. Your OpenAPI file says everything's fine and a billing job somewhere quietly stops running. Lowkey the worst kind of break because nothing errors.

## Be strict about being additive

The default rule I'd use: responses only ever grow. You never remove, never rename, never retype. If you need a different shape, you add a new field next to the old one.

```json
{
  "id": "inv_123",
  "amt": "150000",
  "amount": { "value": 150000, "currency": "IDR" }
}
```

Ugly? Yes. Does it break anyone? No. Both fields live for a while, and the old one gets a death date. This is the expand and contract pattern (you'll see it in database migrations too): expand the surface, move everyone over, then contract by removing the old thing.

The same idea applies to requests, but in reverse. Accept both the old and new input forms for a while.

```ts
import { z } from "zod";

const CreateInvoice = z
  .object({
    amt: z.number().int().optional(), // deprecated
    amount: z
      .object({ value: z.number().int(), currency: z.string().length(3) })
      .optional(),
  })
  .refine((v) => v.amt !== undefined || v.amount !== undefined, {
    message: "amount is required",
  });

function normalize(input: z.infer<typeof CreateInvoice>) {
  if (input.amount) return input.amount;
  return { value: input.amt!, currency: "IDR" };
}
```

The trick is the `normalize` step. Convert at the edge, once, so the rest of your code only ever sees the new shape. If the old field leaks into your domain logic you'll never be able to delete it, because "just one more place" reads it.

## Tell clients to expect surprises

Additive changes are only safe if clients are tolerant. A client that crashes when it sees an unknown JSON key, or throws on an unknown enum value, turns your harmless new field into an incident. This is the old tolerant reader idea: ignore what you don't recognize.

You can't control other people's code, but you can write it down. Put one sentence in your docs: "New fields and new enum values may be added at any time; clients must ignore what they don't understand." It feels pedantic. It's also the thing you point at, politely, when someone's strict deserializer explodes.

For enums specifically, I'd think twice before adding a value to an existing one that clients switch on. Adding `"refunded"` to a status list is technically additive, but every `switch` without a default branch just got a new way to fail. Sometimes a new field is the safer move than a new value.

## Deprecate with a deadline, not a vibe

"Deprecated" in a docs page that nobody reads is not deprecation. It's a diary entry. What helps:

- A `Deprecation` and `Sunset` header on responses that touch the old thing. These are real HTTP headers now (the Sunset one is RFC 8594), and some client libraries and gateways surface them in logs.
- A changelog people can subscribe to.
- An actual date, and an owner who will actually pull the trigger on it.

The date matters more than the format. An undated deprecation lives forever, I promise you. There's a TODO from 2019 somewhere in your codebase that proves it.

## Find out who still calls the old thing

This is the step most teams skip, and it's the one that makes deletion safe. Before you remove anything, measure usage. A tiny middleware that logs which deprecated fields or routes get hit, and by whom, is worth more than any amount of announcement emails.

```ts
import type { Request, Response, NextFunction } from "express";

export function trackDeprecated(feature: string) {
  return (req: Request, res: Response, next: NextFunction) => {
    const client = req.header("x-client-id") ?? req.ip;
    console.warn(JSON.stringify({ msg: "deprecated_used", feature, client, path: req.path }));
    res.setHeader("Deprecation", "true");
    next();
  };
}
```

Wire that to a counter in whatever metrics system you already have. Then you can answer the only question that matters: is anyone still using this? If the count drops to zero for a few weeks, delete it. If it doesn't, you now have a list of names to go talk to, which is a much nicer conversation than a postmortem.

This depends on having some way to identify callers, an API key, a client ID header, something. If you don't have that, add it now, before you need it. Future you, three weeks into a deprecation, will be grateful.

## When you really do need a breaking change

Sometimes additive isn't enough. The data model changed, or the old shape is actively dangerous. Then you version, and I'd keep it simple. Put a version in the URL (`/v2/invoices`) or a header, whichever your consumers can handle more easily. URL versions are uglier but they're obvious in logs and easy to curl, and honestly that matters at 3am.

Two rules I'd hold to. Version the whole surface that changed, not one field. And run v1 and v2 off the same underlying logic with thin adapters at the edge, not two forks of the codebase. Two forks means every bugfix gets written twice, and one of them gets forgotten.

Also: every version you ship is a version you maintain. Don't reach for `/v2` because a field name annoys you. Reach for it when additive changes genuinely can't express what you need.

## What I'd do on Monday

Pick one wart in an API you own. Add the new shape next to the old one, normalize at the edge, add the usage counter, and set a date you'll actually check. Then go look at the counter in two weeks. I still don't have a great answer for partners who never read anything and never update, so if you've found a polite way to deal with those, I'd like to hear it.
