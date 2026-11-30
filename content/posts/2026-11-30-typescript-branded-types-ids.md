---
title: "How to Use Branded Types in TypeScript for Safer IDs"
subtitle: "Stop passing a customer ID where an invoice ID goes. A small trick that makes the compiler catch it."
tags: [typescript, backend, type-safety, nodejs]
---

Here's a bug that TypeScript will happily let you ship: you call `getInvoice(customerId)` instead of `getInvoice(invoiceId)`. Both are strings. The compiler shrugs, the query returns nothing, and somebody gets a very confusing 404 at an inconvenient hour.

If you've worked on anything billing-shaped, you know the feeling. Accounts, customers, invoices, subscriptions, payments. Every one of them has an ID, and every one of those IDs is a `string` (or a `number`, if your database is feeling retro). The type system sees no difference between them, so it can't help you. This is where branded types in TypeScript come in, and honestly they're one of the cheapest safety upgrades I know.

## The problem: everything is a string

Look at this function signature:

```ts
function refundPayment(paymentId: string, customerId: string, amount: number) {
  // ...
}
```

Two strings next to each other. Swap them and everything still compiles. Code review might catch it, if the reviewer is awake and the diff is small. Neither is guaranteed (ngl, my review attention span after lunch is not something I'd put in a runbook).

The usual fix is "just be careful", which is the engineering equivalent of "just don't touch the stove". It works until it doesn't.

## What a brand actually is

TypeScript is structurally typed. Two types are compatible if their shapes match, names don't matter. So to make two string types incompatible, you give each one a fake extra property that only exists at the type level:

```ts
type Brand<T, B extends string> = T & { readonly __brand: B };

type CustomerId = Brand<string, "CustomerId">;
type InvoiceId = Brand<string, "InvoiceId">;
type PaymentId = Brand<string, "PaymentId">;
```

That `__brand` property never exists at runtime. Nobody sets it. It's a ghost that only the compiler can see. But now a `CustomerId` is not assignable to an `InvoiceId`, because the brand literals differ.

```ts
function getInvoice(id: InvoiceId) { /* ... */ }

declare const customerId: CustomerId;
getInvoice(customerId);
// Error: Type 'CustomerId' is not assignable to type 'InvoiceId'.
```

That's the whole trick. The rest of this post is about how to use it without making your codebase miserable.

## Creating branded values

You can't just write `const id: InvoiceId = "inv_123"`, because a plain string lacks the brand. That's the point. You need a single doorway where raw strings become branded ones, and that doorway is where validation lives.

```ts
const INVOICE_PREFIX = "inv_";

function toInvoiceId(raw: string): InvoiceId {
  if (!raw.startsWith(INVOICE_PREFIX) || raw.length < 8) {
    throw new Error(`Invalid invoice id: ${raw}`);
  }
  return raw as InvoiceId;
}
```

The `as InvoiceId` cast is the only unsafe line, and it's tucked inside a function that checked the thing first. Everywhere else in the app, you get the guarantee for free: if a value has type `InvoiceId`, someone already validated it.

I like this a lot at system boundaries. HTTP handlers, queue consumers, webhook receivers. Parse once at the edge, then pass the branded type inward. Your service layer stops re-checking "is this string even shaped like an ID" because the type already says so.

## Where it earns its keep

Three places I'd reach for it first.

**Function arguments that look alike.** The `refundPayment(paymentId, customerId)` case above. After branding, swapping them is a compile error instead of a Friday incident.

**Different units of the same primitive.** Money is the classic one. `number` for rupiah and `number` for cents are both just numbers, and mixing them is a fun way to refund 100x too much.

```ts
type Rupiah = Brand<number, "Rupiah">;
type Sen = Brand<number, "Sen">;

const toSen = (r: Rupiah): Sen => Math.round(r * 100) as Sen;
```

Now conversion has to go through a function. You can't accidentally add a `Sen` to a `Rupiah` without the compiler asking what you meant.

**"Validated" versus "raw".** Same idea, applied to data states: `UnsafeHtml` versus `SanitizedHtml`, `RawEmail` versus `NormalizedEmail`. The function that renders HTML only accepts the sanitized one. You physically can't forget the sanitize step, because the types won't line up.

## Using Zod to produce brands

If you're already parsing input with Zod (and if you read my post on validating LLM output, you might be), it has a built-in `.brand()` that does this for you:

```ts
import { z } from "zod";

const InvoiceIdSchema = z.string().startsWith("inv_").min(8).brand<"InvoiceId">();
type InvoiceId = z.infer<typeof InvoiceIdSchema>;

const id = InvoiceIdSchema.parse(req.params.id); // InvoiceId
```

Parsing and branding happen in one step, so the only way to get an `InvoiceId` is to pass validation. No hand-rolled cast, no doorway function to forget about. If your project already uses Zod at the edges, this is probably what I'd do.

## The annoying parts

It's not free, and I don't want to oversell it.

Database rows come back as plain strings. Your ORM or query builder doesn't know about your brands, so you'll need to cast on the way out, or map rows through a function. That's friction, and a cast is a cast: if you brand the wrong column, the compiler can't save you. Brands protect you from mixing values up, not from lying at the boundary.

Test data gets wordy too. Instead of `"inv_1"` you write `toInvoiceId("inv_00000001")` everywhere, or build small factory helpers. Fine, but it's a tax.

And brands vanish at runtime. Serialize to JSON, send it over Kafka, read it back on the other side: it's a plain string again, and you have to re-brand at the consumer. Which, to be fair, is the right place to validate anyway. Still, it means the safety stops at process boundaries, so don't expect it to catch cross-service mixups.

One more thing: don't brand everything. If a string is used in exactly one place, a brand is just ceremony. I'd save it for IDs and units that travel through many functions and sit next to lookalikes. If you brand every string in the codebase, it's giving "type astronaut" and your teammates will rightfully stop speaking to you.

## A tiny migration path

You don't need to convert the whole repo in one go. Pick the one pair of IDs that has already bitten someone, brand just those, and let the compiler show you every call site that was quietly wrong. In my experience, the first time you do this on a mature codebase you find at least one place that was passing the wrong ID and working by accident (usually because the two IDs happened to be equal in some test fixture).

That alone justifies the ten lines of setup.

So the takeaway: find the two string types in your code that are most likely to get swapped, add a `Brand` helper, and put validation in exactly one function per type. Everything else follows from the compiler complaining.
