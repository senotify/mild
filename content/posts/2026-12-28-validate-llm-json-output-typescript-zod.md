---
title: "How to Validate LLM JSON Output in TypeScript with Zod"
subtitle: "Models return JSON that looks right until it isn't. Here's how to parse, validate and retry so bad output never reaches your database."
tags: [ai, llm, typescript, zod, backend]
---

Every LLM integration I've seen has the same moment. Someone writes `JSON.parse(response.text)`, it works on ten test prompts, it ships, and then on a quiet Sunday the model returns the JSON wrapped in a markdown fence with a friendly "Here's your data!" on top. Your parser throws. Or worse, it doesn't throw, and a field you expected to be a number is the string `"approximately 42"`.

The fix is boring and it's the same fix we use for any untrusted input: treat the model like a stranger on the internet. Parse, validate, and decide what happens when it fails. Here's how I'd do it in TypeScript with Zod.

## The model is not your friend (it's a very confident intern)

Even when you ask nicely for JSON, you get a few failure modes over and over:

- Prose around the JSON, or a ```json fence.
- Missing fields, or extra ones you never asked for.
- The right field with the wrong type (`"3"` instead of `3`).
- Enum values that are almost right ("High" instead of "high").
- Truncated output because you hit the token limit mid-object.

Lowkey, the truncation one is the sneakiest, because the output looks fine until the last brace never shows up.

Structured output features from providers help a lot, and you should use them when you have them. But they don't remove the need for validation on your side. Schema support differs between providers and models, and you still own the code that sits between "bytes arrived" and "row inserted". Validation is cheap. Cleaning up bad rows is not.

## Start with a schema, not a hope

Define what you actually want. Zod gives you the runtime check and the TypeScript type from one definition, so they can't drift apart.

```typescript
import { z } from "zod";

export const TicketTriage = z.object({
  category: z.enum(["billing", "bug", "feature_request", "other"]),
  priority: z.enum(["low", "medium", "high"]),
  summary: z.string().min(1).max(200),
  needsHuman: z.boolean(),
});

export type TicketTriage = z.infer<typeof TicketTriage>;
```

A few opinions here. Use enums wherever the set of values is closed, because "free text that should be one of four things" is how you end up with a dashboard that has seven spellings of "billing". Put `max` on strings, because models occasionally decide your 200 character summary should be an essay. And keep the schema small. Every field you add is another chance for the model to get it wrong.

## Extract, then parse, then validate

Three separate steps, and I like keeping them separate so the error tells you which one broke.

```typescript
function extractJson(raw: string): string {
  const fenced = raw.match(/```(?:json)?\s*([\s\S]*?)```/);
  if (fenced) return fenced[1].trim();

  const start = raw.indexOf("{");
  const end = raw.lastIndexOf("}");
  if (start !== -1 && end > start) return raw.slice(start, end + 1);

  return raw.trim();
}

type ParseResult<T> =
  | { ok: true; data: T }
  | { ok: false; error: string };

export function parseModelOutput<T>(
  raw: string,
  schema: z.ZodType<T>,
): ParseResult<T> {
  let json: unknown;
  try {
    json = JSON.parse(extractJson(raw));
  } catch {
    return { ok: false, error: "Output was not valid JSON." };
  }

  const result = schema.safeParse(json);
  if (!result.success) {
    return { ok: false, error: z.prettifyError(result.error) };
  }
  return { ok: true, data: result.data };
}
```

Two notes. I use `safeParse` instead of `parse` because a validation failure from a model isn't exceptional, it's Tuesday. Returning a result keeps the happy path and the sad path both visible in the types. And `z.prettifyError` is from Zod 4; on Zod 3 you'd format `result.error.issues` yourself, which is a few lines of mapping over `path` and `message`.

The brace-slicing fallback in `extractJson` is a hack. It works fine for objects, it will do something dumb with a response that contains two separate JSON blobs, and I'm ok with that because the validation step right after it will catch the dumb result.

## Retry with the error message, once or twice

Here's the part that surprised me the first time I tried it: models are pretty good at fixing their own output when you show them exactly what was wrong. So the retry shouldn't just resend the same prompt and pray. It should include the failure.

```typescript
type Message = { role: "user" | "assistant"; content: string };

export async function getStructured<T>(
  callModel: (messages: Message[]) => Promise<string>,
  prompt: string,
  schema: z.ZodType<T>,
  maxAttempts = 3,
): Promise<T> {
  const messages: Message[] = [{ role: "user", content: prompt }];
  let lastError = "unknown";

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    const raw = await callModel(messages);
    const parsed = parseModelOutput(raw, schema);

    if (parsed.ok) return parsed.data;

    lastError = parsed.error;
    messages.push(
      { role: "assistant", content: raw },
      {
        role: "user",
        content:
          `Your last reply failed validation:\n${parsed.error}\n` +
          `Reply again with only the corrected JSON object.`,
      },
    );
  }

  throw new Error(`LLM output failed validation after ${maxAttempts} attempts: ${lastError}`);
}
```

I'd cap attempts at two or three. If the model can't produce valid output in three tries, a fourth try is just a more expensive way to be disappointed. Each retry costs tokens and latency, and in a request path that a user is waiting on, that adds up fast.

Also, the retry only helps with shape problems. If the model is wrong about the facts (it labeled a bug as billing), Zod has no opinion. That's a different problem and it's what evals are for.

## Decide what failure means before it happens

After the retries run out, you need a plan. This is the design question I see skipped most, so spend a minute on it.

For a background job, failing loudly and sending the item to a dead-letter queue is usually right. Someone can look at it later, and nothing bad got written. For a user-facing feature, you probably want a fallback: show the raw text, route to a human, or use a safe default like `needsHuman: true`. Whatever you pick, don't silently coerce garbage into something plausible. A wrong row that looks valid is the worst outcome here, because nobody notices until a customer does.

And log the raw output when validation fails (mind the PII, though, depending on what you're sending the model). When someone asks "why did triage break last night", the answer is almost always sitting in that string, and without it you're debugging by vibes.

## A few small things that save you later

Use `.strict()` on the object if extra fields should count as a failure, or leave the default (strip unknown keys) if you only care about the ones you asked for. I lean toward the default, since models love adding a helpful `reasoning` field nobody requested.

Avoid `z.coerce.number()` unless you really mean it. It will turn `""` into `0` and `null` into `0`, which is exactly the "plausible garbage" you were trying to keep out.

Keep the schema next to the prompt. When someone changes one without the other, the retry loop will quietly burn money making up the difference, and you'll only find out from the invoice.

And check the stop reason from your provider if it exposes one. A response that ended because of a length limit is truncated no matter how nice the first half looks, so you can skip the parse and go straight to a retry with a bigger limit or a smaller ask.

## Where I landed

I still haven't found a clean answer for streaming structured output, where you'd like to validate partial objects as they arrive. Partial-JSON parsers exist, but validating half an object against a strict schema gets awkward quickly, so for now I wait for the full response in anything that writes data.

For everything else, the takeaway is small: schema in Zod, `safeParse` instead of `parse`, retry with the validation error at most a couple of times, and a deliberate fallback when it still fails. Do that before the first production prompt, not after the first weird Sunday.
