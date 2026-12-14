---
title: "How to Hash Passwords with Argon2 in Node.js"
subtitle: "Pick sane Argon2id parameters, verify without leaking timing, and migrate old bcrypt or SHA hashes without making anyone reset a password."
tags: [security, nodejs, authentication, backend]
---

Somewhere, right now, a production database has a column called `password` full of unsalted MD5. I'd bet money on it. Maybe it's the internal admin tool nobody owns, maybe it's the thing from 2017 that "we'll migrate next quarter."

If you're writing new auth code in Node.js, the answer to "how do I hash passwords" is short: use Argon2id, let the library handle salts, and store the encoded string it gives you. The rest of this post is the stuff around that sentence, because that's where people actually get hurt.

## Why not just SHA-256?

SHA-256 is fast. That's the whole problem. A decent GPU can try billions of SHA-256 guesses per second, so a leaked table of SHA-256 hashes of human-chosen passwords falls over in an afternoon. Salting stops rainbow tables, but it does nothing about raw guessing speed.

Password hashing functions are deliberately slow and, in Argon2's case, deliberately memory-hungry. Memory is the part that matters: it's expensive to parallelize on GPUs and ASICs. You want each guess to cost the attacker real RAM, not just real cycles.

Argon2 won the Password Hashing Competition and is standardized in RFC 9106. It comes in three flavors (Argon2d, Argon2i, Argon2id). Use Argon2id. It's the hybrid, it's what OWASP recommends first, and you don't have to think about it again.

## The basic version

The `argon2` package on npm (a binding to the reference C implementation) defaults to Argon2id, but I like being explicit so nobody wonders later.

```ts
import argon2 from "argon2";

export async function hashPassword(plain: string): Promise<string> {
  return argon2.hash(plain, {
    type: argon2.argon2id,
    memoryCost: 19456, // KiB, so about 19 MiB
    timeCost: 2,
    parallelism: 1,
  });
}

export async function verifyPassword(
  hash: string,
  plain: string,
): Promise<boolean> {
  try {
    return await argon2.verify(hash, plain);
  } catch {
    // malformed hash in the DB: treat as a failed login, log it elsewhere
    return false;
  }
}
```

That output looks like `$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>`. Salt, parameters and version are all inside that one string. Store the whole thing in a single `TEXT` column. Don't split it up, don't add a `salt` column, don't get creative. (I've seen the `salt` column. It's lonely and it's always empty.)

The numbers above are one of the OWASP minimum configurations (19 MiB, 2 iterations, 1 lane). They list a few equivalent trade-offs, like more memory with fewer iterations. Treat them as a floor, not a target.

## Tuning for your own hardware

Here's the part where I'll admit there's no universal right answer. The right parameters are "as expensive as you can tolerate on login, on your actual servers, under your actual load."

A reasonable approach: measure. Run the hash a few times on the machine type you deploy to and see how long it takes.

```ts
import argon2 from "argon2";

async function bench(memoryCost: number, timeCost: number) {
  const runs = 5;
  const start = performance.now();
  for (let i = 0; i < runs; i++) {
    await argon2.hash("correct horse battery staple", {
      type: argon2.argon2id,
      memoryCost,
      timeCost,
      parallelism: 1,
    });
  }
  const avg = (performance.now() - start) / runs;
  console.log(`m=${memoryCost} t=${timeCost}: ${avg.toFixed(0)} ms`);
}

await bench(19456, 2);
await bench(47104, 1);
await bench(65536, 3);
```

I usually aim for somewhere in the range of 100 to 500 ms per hash, depending on how much login traffic there is. Then multiply by your peak concurrent logins and check you won't fall over. Memory is the one that bites: 100 simultaneous logins at 64 MiB each is 6.4 GB of RAM you didn't budget for. That's a very exciting way to learn about the OOM killer.

Which brings up a thing worth saying out loud: login endpoints that do expensive hashing are a DoS target. Rate limit them. Per account and per IP, both.

## Does hashing block the event loop?

No, and this surprised me the first time. The `argon2` package does its work on the libuv threadpool, so `await argon2.hash(...)` doesn't freeze your server. But that threadpool has only 4 threads by default, and it's shared with things like `fs` and DNS lookups. Ten simultaneous logins can queue up behind each other, and your unrelated file reads get stuck in line with them.

If login volume is meaningful, either raise `UV_THREADPOOL_SIZE` (and mind the memory math above) or push hashing to a separate service. For most apps I'd just do the first and move on.

## Verification and timing

Don't compare hashes yourself with `===`. `argon2.verify` re-derives the hash from the parameters embedded in the stored string and does a constant-time comparison for you. That's one less place to be clever.

There's a subtler leak though. If the user doesn't exist, and you return immediately, an attacker can tell valid usernames from invalid ones just by measuring response time. Existing user: 300 ms. Unknown user: 2 ms. Congrats, you built a username oracle.

The fix is boring: verify against a dummy hash when the user isn't found.

```ts
// generated once at startup with the same parameters as real hashes
const DUMMY_HASH = await hashPassword("not-a-real-password");

export async function login(email: string, password: string) {
  const user = await db.users.findByEmail(email);
  const ok = await verifyPassword(user?.passwordHash ?? DUMMY_HASH, password);
  if (!user || !ok) {
    return { ok: false as const };
  }
  return { ok: true as const, userId: user.id };
}
```

Same error message for both cases too. "Invalid email or password." Not "no such user," not "wrong password." Your product manager will ask for friendlier errors at some point. Say no, nicely.

## Rehashing when parameters change

You will eventually want to bump the cost. Hardware gets faster, guidance changes. Because the parameters live in each hash, old and new hashes coexist happily. On a successful login, check whether the stored hash is stale and quietly upgrade it:

```ts
export async function loginAndUpgrade(email: string, password: string) {
  const user = await db.users.findByEmail(email);
  const ok = await verifyPassword(user?.passwordHash ?? DUMMY_HASH, password);
  if (!user || !ok) return { ok: false as const };

  if (argon2.needsRehash(user.passwordHash, {
    type: argon2.argon2id,
    memoryCost: 19456,
    timeCost: 2,
    parallelism: 1,
  })) {
    const fresh = await hashPassword(password);
    await db.users.updatePasswordHash(user.id, fresh);
  }
  return { ok: true as const, userId: user.id };
}
```

This is the trick that makes migrations painless. You can't rehash a hash (you don't have the plaintext), but you do have the plaintext for about two seconds during each login. Use it.

## Migrating from bcrypt or something worse

Same idea, different check. Detect the old format by its prefix (bcrypt hashes start with `$2a$`, `$2b$` or `$2y$`), verify with the old library, then rewrite as Argon2id.

For the truly cursed case, where the table holds raw SHA-1 or MD5, there's a nicer option than waiting for everyone to log in: wrap the old hash. Compute `argon2(old_hash)` for every row in a one-off script, flag the rows as `legacy_wrapped`, and at login compute the old hash first, then the Argon2 check. After a successful login, replace it with a clean Argon2id of the real password. That way the weak hashes are off disk today, not "whenever users come back."

Is bcrypt actually bad, though? Not really. If you're on bcrypt with a sensible cost factor, you're fine, and I wouldn't drop everything to migrate. The two caveats: bcrypt truncates input at 72 bytes, and it isn't memory-hard. Argon2id is better for new code. Existing bcrypt is a "when you're next in there" job.

## Things I'd skip

Peppers (a secret key mixed into the hash) can help if your DB leaks but your app secrets don't. They also add key rotation headaches. I'd only add one if you already have a proper secrets manager and someone who'll own it.

And don't invent your own scheme, like hashing twice or concatenating the username "for extra security." Every home-grown trick I've seen was either pointless or made things worse.

If you do one thing after reading this, grep your codebase for `createHash('sha` near anything that says password. Then fix it before the next audit finds it for you.
