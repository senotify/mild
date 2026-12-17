---
title: "TypeScript Discriminated Unions and Exhaustive Switch Checks"
subtitle: "Use a never-typed default branch so the compiler yells at you when someone adds a new variant and forgets half the codebase."
tags: [typescript, patterns, backend, javascript]
---

Somebody adds a new payment status to the codebase on a Tuesday afternoon. Tests pass. CI is green. Three weeks later a customer's invoice sits in limbo because one `switch` statement in a file nobody remembers just... fell through and returned `undefined`. If that sounds familiar, TypeScript discriminated unions with exhaustive checks are the cheapest fix I know.

I've seen this shape of bug in billing code more than I'd like to admit. Status fields grow. Handlers don't. And a string union that nobody enforces is just a polite suggestion.

## The setup: a union with a tag

A discriminated union is a union of object types that all share one field with a literal type, the "discriminant". TypeScript uses that field to narrow the type for you.

```ts
type PaymentEvent =
  | { kind: "created"; id: string; amount: number }
  | { kind: "paid"; id: string; paidAt: Date }
  | { kind: "failed"; id: string; reason: string }
  | { kind: "refunded"; id: string; refundId: string };

function describe(event: PaymentEvent): string {
  switch (event.kind) {
    case "created":
      return `Invoice ${event.id} created for ${event.amount}`;
    case "paid":
      return `Invoice ${event.id} paid at ${event.paidAt.toISOString()}`;
    case "failed":
      return `Invoice ${event.id} failed: ${event.reason}`;
    case "refunded":
      return `Invoice ${event.id} refunded via ${event.refundId}`;
  }
}
```

Inside each `case`, TypeScript knows exactly which variant you have. `event.reason` only exists in the `failed` branch. Try to read it in `paid` and the compiler says no. That alone is worth the price of admission.

(Compare that to the optional-fields-everywhere style: one big object with `reason?: string`, `refundId?: string`, `paidAt?: Date`. It's giving "every field might exist, good luck".)

## Where it quietly goes wrong

Now someone adds `{ kind: "disputed"; id: string }` to the union. What happens to `describe`?

Depends on your config, honestly. With `strict` on and an explicit `string` return type, TypeScript will often complain that "not all code paths return a value" or that the function lacks an ending return statement. But that's a side effect, not a guarantee. If the function returns `string | undefined`, or it's a function that returns `void` and just does stuff in each branch, the compiler stays quiet. The new variant slides through and does nothing.

I don't love relying on a side effect for something this important. So make the intent explicit.

## The never trick

When you've handled every variant, whatever's left in the default branch has the type `never`. Nothing can be assigned to `never`. So you assign the leftover value to it on purpose:

```ts
function assertNever(value: never): never {
  throw new Error(`Unhandled variant: ${JSON.stringify(value)}`);
}

function describe(event: PaymentEvent): string {
  switch (event.kind) {
    case "created":
      return `Invoice ${event.id} created for ${event.amount}`;
    case "paid":
      return `Invoice ${event.id} paid at ${event.paidAt.toISOString()}`;
    case "failed":
      return `Invoice ${event.id} failed: ${event.reason}`;
    case "refunded":
      return `Invoice ${event.id} refunded via ${event.refundId}`;
    default:
      return assertNever(event);
  }
}
```

Add `disputed` to the union and this file stops compiling. The error points at `assertNever(event)` and says the `disputed` variant isn't assignable to `never`. It's a bit cryptic the first time you read it, ngl, but it points at exactly the function you forgot.

You get two layers for the price of one. At compile time the build fails. At runtime, if bad data sneaks in (say, a message from a service on a newer version), you throw loudly instead of returning garbage. Which one you want at runtime is a judgment call, and I'll come back to it.

## The version without a helper

If you don't want a helper function, you can do it inline:

```ts
default: {
  const _exhaustive: never = event;
  return _exhaustive;
}
```

Same effect. I tend to prefer the helper because it's one line per switch and the runtime throw comes for free. Your team might prefer the inline version because there's no import. Either is fine. Pick one and stay consistent, because three different exhaustiveness idioms in one repo is how you get a style-guide argument at 4pm on a Friday.

## Records as a second option

A switch isn't the only way to force exhaustiveness. If you're mapping each variant to a value, a `Record` keyed on the discriminant does it with zero ceremony:

```ts
type Kind = PaymentEvent["kind"];

const label: Record<Kind, string> = {
  created: "Created",
  paid: "Paid",
  failed: "Failed",
  refunded: "Refunded",
};
```

Add `disputed` to the union and TypeScript complains that `label` is missing a property. Nice and boring. I use this a lot for UI labels, metric names, and log prefixes, anywhere the output is a plain value and not logic.

The catch is that a `Record` can't narrow the payload. If you need `event.reason` in the failed case, you need the switch.

## The satisfies operator

If you want the lookup object to keep its precise literal types and still be checked for completeness, `satisfies` helps:

```ts
const retryable = {
  created: false,
  paid: false,
  failed: true,
  refunded: false,
} satisfies Record<Kind, boolean>;
```

You still get a compile error when a key is missing, but `retryable.failed` is typed as `true`, not just `boolean`. It's a small thing. Whether it matters depends on whether anything downstream reads those literals, and most of the time it doesn't.

## Should the default branch throw?

This is the part I'm least sure about, so take it as opinion.

Throwing in `assertNever` is right when the union is internal and the compiler is your real safety net. If the code compiles, the default can't run, so the throw is just insurance.

But the moment the data comes from outside (a Kafka message, a webhook, a JSON column), the type is a lie you told the compiler. Producers deploy on their own schedule. A new `kind` shows up at runtime that your types have never heard of, and your consumer throws on every message and the whole partition backs up. Fun.

For boundary code I'd usually validate the input first (Zod or similar), and decide explicitly what to do with an unknown variant: log it, send it to a dead-letter topic, skip it. Then keep the strict `assertNever` inside the core where the types can be trusted. Compile-time exhaustiveness and runtime tolerance are different problems, and mixing them up is how you end up with either silent data loss or a pager at 3am.

I still don't have a clean answer for versioned event schemas where old consumers must survive new variants. Tolerant readers help, but it's a whole other post.

## A tiny checklist, really

Model state as a union with a literal tag instead of a bag of optional fields. Switch on the tag. End every switch with `assertNever` (or use a `Record` when you only need values). And turn on `strict`, because without it half of this quietly stops working.

Next time you add a status to an enum-ish type, don't grep for it. Let the compiler do the grepping, it never gets tired and it doesn't skip the file in `legacy/`.
