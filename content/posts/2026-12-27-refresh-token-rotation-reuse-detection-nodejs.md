---
title: "Refresh Token Rotation with Reuse Detection in Node.js"
subtitle: "Rotate refresh tokens on every use, catch stolen ones with token families, and stop a leaked token from living for 30 days."
tags: [security, nodejs, authentication, postgres]
---

Somewhere in your database there's a refresh token that's valid for 30 days, sitting in a browser's localStorage, a log line, or a support engineer's screenshot. Congratulations, that's a password with a long expiry date and no complaints department.

Short-lived access tokens are the easy half of the story. The refresh token is where the real risk lives, because it's the thing that mints new access tokens for weeks. Rotation with reuse detection is the standard fix, and it's less scary than it sounds. Here's how I'd build it in Node.js with Postgres.

## The idea in two sentences

Every time a client uses a refresh token, you hand back a brand new one and invalidate the old one. If someone ever presents an already-used token, you assume it was stolen and kill the whole chain.

That's it. The rest is bookkeeping, plus a few ugly edge cases that I'll get to, because they're the reason people ship this wrong.

## Why plain refresh tokens aren't enough

Say an attacker copies your refresh token. With a static token, they can use it quietly for its entire lifetime, and you'll never know. Your user keeps using the same token too, so there's no signal anywhere.

With rotation, the token is single-use. Now there are two parties holding the same token, and only one of them can win the race. Whoever loses presents a token that's already been spent. That's your tripwire. It doesn't prevent theft, ngl, but it turns silent theft into a loud event.

## Token families

The trick that makes reuse detection work is a "family". Every login creates a new family id. Each refresh token belongs to a family, and rotating produces a new token in the same family.

When a spent token shows up again, you revoke the entire family. The attacker's newest token dies, and so does the legitimate user's, so the user has to log in again. Annoying, but a re-login beats a hijacked account.

Schema first:

```sql
CREATE TABLE refresh_tokens (
  id            uuid PRIMARY KEY,
  family_id     uuid NOT NULL,
  user_id       bigint NOT NULL,
  token_hash    bytea NOT NULL UNIQUE,
  expires_at    timestamptz NOT NULL,
  used_at       timestamptz,
  revoked_at    timestamptz,
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX refresh_tokens_family_idx ON refresh_tokens (family_id);
CREATE INDEX refresh_tokens_user_idx ON refresh_tokens (user_id);
```

Note `token_hash`. Don't store the raw token. Treat it like a password: if your database leaks, the tokens shouldn't be usable. Since these are long random strings (not human-chosen), a fast hash like SHA-256 is fine here. You don't need Argon2 for 256 bits of randomness.

## Issuing tokens

The token itself is just random bytes. No JWT needed for the refresh token, honestly. It's an opaque lookup key, and making it a JWT only gives you something extra to get wrong.

```ts
import { createHash, randomBytes, randomUUID } from "node:crypto";
import type { Pool } from "pg";

const REFRESH_TTL_MS = 30 * 24 * 60 * 60 * 1000;

const sha256 = (value: string) =>
  createHash("sha256").update(value).digest();

export async function issueRefreshToken(
  db: Pool,
  userId: number,
  familyId: string = randomUUID(),
) {
  const raw = randomBytes(32).toString("base64url");
  await db.query(
    `INSERT INTO refresh_tokens (id, family_id, user_id, token_hash, expires_at)
     VALUES ($1, $2, $3, $4, $5)`,
    [randomUUID(), familyId, userId, sha256(raw), new Date(Date.now() + REFRESH_TTL_MS)],
  );
  return { raw, familyId };
}
```

On login you call it with no family id. On rotation you pass the existing one.

## Rotating, and the part that has to be atomic

Here's where it gets fiddly. Two requests can arrive with the same token at nearly the same moment (a double-clicked button, two tabs, a flaky mobile network that retries). If you do "SELECT, check, UPDATE" as separate steps, both can pass the check and you've minted two children from one parent.

So make the "mark as used" step the gatekeeper, and let the database decide who wins:

```ts
export async function rotateRefreshToken(db: Pool, raw: string) {
  const client = await db.connect();
  try {
    await client.query("BEGIN");

    const { rows } = await client.query(
      `UPDATE refresh_tokens
          SET used_at = now()
        WHERE token_hash = $1
          AND used_at IS NULL
          AND revoked_at IS NULL
          AND expires_at > now()
        RETURNING user_id, family_id`,
      [sha256(raw)],
    );

    if (rows.length === 0) {
      await handleFailedRotation(client, raw);
      await client.query("COMMIT");
      return null;
    }

    const { user_id, family_id } = rows[0];
    const next = await issueRefreshToken(client as unknown as Pool, user_id, family_id);
    await client.query("COMMIT");
    return { userId: user_id, refreshToken: next.raw };
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

The single `UPDATE ... WHERE used_at IS NULL` is atomic, so exactly one caller gets a row back. The other gets nothing, and that's the interesting branch.

(Yes, the `as unknown as Pool` cast is ugly. In real code I'd type the helper to accept anything with a `query` method. I left it because the point is the SQL.)

## Detecting reuse

When the update returns zero rows, the token is either unknown, expired, revoked, or already used. Only the last one is a theft signal:

```ts
async function handleFailedRotation(client: PoolClient, raw: string) {
  const { rows } = await client.query(
    `SELECT family_id, used_at FROM refresh_tokens WHERE token_hash = $1`,
    [sha256(raw)],
  );
  const row = rows[0];
  if (row && row.used_at) {
    await client.query(
      `UPDATE refresh_tokens
          SET revoked_at = now()
        WHERE family_id = $1 AND revoked_at IS NULL`,
      [row.family_id],
    );
  }
}
```

Add the `PoolClient` import from `pg`. An unknown hash just returns null and you respond 401. A used hash nukes the family.

## The grace window problem

Now the edge case that bites everyone. Your mobile client sends a refresh request, the server rotates, and the response never arrives because the train went into a tunnel. The client retries with the old token. To your server that looks identical to theft, and you've just logged out a perfectly innocent commuter.

Two ways to deal with it. One: accept some false positives and tell the client to just log in again. Two: add a short grace window, say 10 to 30 seconds, where a recently used token is allowed to be retried and you return the same child token (or simply don't revoke the family yet). The second is friendlier but more code, and you have to be careful that the grace window doesn't become the new hole.

I'd start with the strict version and only add grace if the logs show real users getting kicked out. Your mileage may vary, especially if your clients live on bad networks. A billing portal used from an office is a different animal from a consumer app used on a bus.

## Cookies, not localStorage

Where does the client keep the thing? I'd put it in an `HttpOnly`, `Secure`, `SameSite=Strict` cookie scoped to the refresh endpoint's path:

```ts
res.cookie("refresh_token", token.refreshToken, {
  httpOnly: true,
  secure: true,
  sameSite: "strict",
  path: "/auth/refresh",
  maxAge: REFRESH_TTL_MS,
});
```

An XSS bug can still make requests as the user, but it can't read the token and walk away with it. That's a much smaller blast radius than localStorage, where any script on the page can grab it and have a nice day.

## Housekeeping nobody mentions

Used and expired rows pile up. Delete rows whose `expires_at` passed a while ago with a scheduled job, but keep recently used rows around long enough for reuse detection to work (a used token only matters until it would have expired anyway). Also expose a "log out everywhere" action: it's one `UPDATE ... SET revoked_at = now() WHERE user_id = $1`, and your support team will thank you.

One thing I still don't have a clean answer for is how to tell the user why they were logged out after a family revocation. "Your session ended" is vague, and "we think your token was stolen" is alarming when it was probably the tunnel. If you've found wording that works, I'd like to steal it.

Takeaway: make refresh tokens single-use, group them by family, and let one atomic `UPDATE` decide who wins the race.
