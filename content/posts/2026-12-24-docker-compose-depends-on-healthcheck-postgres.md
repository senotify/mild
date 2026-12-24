---
title: "Docker Compose depends_on Healthcheck: Wait for Postgres"
subtitle: "Why depends_on alone doesn't wait for your database, and how service_healthy, pg_isready and a few retries fix the startup race."
tags: [docker, devops, postgres, docker-compose]
---

You run `docker compose up`, your API container starts, tries to connect to Postgres, and dies with `ECONNREFUSED`. You run it again. It works. You tell nobody and carry on with your day. Congratulations, you have a race condition and it's wearing a Docker logo.

I've watched this exact thing eat an afternoon more than once, usually because someone says "but I wrote `depends_on`!" with real heartbreak in their voice. So let's talk about what `depends_on` actually does, and what you want instead.

## What depends_on really means

By default, `depends_on` only controls start order. Compose starts the `db` container, then starts the `api` container. That's it. It doesn't wait for Postgres to finish initializing, it doesn't wait for the port to open, it waits for the container *process to be created*.

And Postgres on a fresh volume is slow to get ready. It runs `initdb`, runs any scripts in `/docker-entrypoint-initdb.d`, restarts itself, and only then accepts real connections. Your Node app boots in about 400ms and goes knocking on a door that hasn't been built yet.

```yaml
# This looks right and is lowkey a lie
services:
  db:
    image: postgres:16
  api:
    build: .
    depends_on:
      - db
```

The short form means `condition: service_started`. "Started" is a very generous word here.

## The fix: a healthcheck plus service_healthy

Give the database a healthcheck, then tell the dependent service to wait for it to be healthy.

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s

  api:
    build: .
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/appdb
    depends_on:
      db:
        condition: service_healthy

volumes:
  pgdata:
```

Now Compose holds the `api` container until `db` reports healthy. `pg_isready` ships inside the official Postgres image, so you don't need to install anything.

A few notes on those numbers, because I tuned them by feel and your mileage may vary.

`interval` is how often the check runs. `retries` is how many consecutive failures before the container is marked unhealthy. `start_period` is a grace window where failures don't count against you, which is handy for the slow first boot on an empty volume. Without it, a cold start can burn through your retries before Postgres has even finished initdb.

One gotcha: the `-U` and `-d` flags matter. If you run bare `pg_isready` and your user isn't `postgres`, you'll see log noise like `FATAL: role "root" does not exist` every few seconds. It still works, since `pg_isready` only checks that the server accepts connections, but it makes your logs look like a crime scene.

## pg_isready is not "ready for your app"

Here's a subtle one. `pg_isready` tells you the server is accepting connections. It does not tell you your migrations ran, your seed data exists, or the role your app uses has the right grants.

Postgres' entrypoint script is actually sneaky about this. During first init it starts a temporary server listening only on a unix socket, runs your init scripts, shuts it down, and starts the real one. Since `pg_isready` over TCP only passes against the real server, you mostly get the right behavior. But "mostly" is doing some work in that sentence, and I'd rather not rely on it for anything that matters.

If you need migrations done before the API starts, make that a separate one-shot service:

```yaml
  migrate:
    build: .
    command: ["npm", "run", "migrate"]
    depends_on:
      db:
        condition: service_healthy

  api:
    build: .
    depends_on:
      migrate:
        condition: service_completed_successfully
```

`service_completed_successfully` waits for the dependency to exit with code 0. If the migration fails, the API never starts and you get a loud failure instead of a half-broken app. I like this a lot more than running migrations on boot inside the API, which gets spicy the moment you scale to two replicas.

## Same trick for Redis and friends

Redis has the same story. The check is a one-liner:

```yaml
  redis:
    image: redis:7
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
```

And your app can wait on both:

```yaml
  api:
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
```

For your own services, you can healthcheck an HTTP endpoint, but the image needs `curl` or `wget` for that. Slim and distroless images usually have neither, so you either add one, or write a tiny script in your own language. This is where I've seen people give up and sprinkle `sleep 10` into an entrypoint. Please don't. A sleep is a prayer, and prayers aren't a startup strategy.

## Your app should still retry

Now the honest part: even with all of this, I wouldn't trust compose ordering as the *only* protection. Production doesn't have a `depends_on`. Kubernetes doesn't wait for your database before starting your pod, the database can restart at 3am, and a network blip doesn't care about your YAML.

So the app itself should retry its initial connection with backoff. Something like this in Node with `pg`:

```typescript
import { Pool } from "pg";

const pool = new Pool({ connectionString: process.env.DATABASE_URL });

async function waitForDb(attempts = 10, delayMs = 1000): Promise<void> {
  for (let i = 1; i <= attempts; i++) {
    try {
      await pool.query("SELECT 1");
      return;
    } catch (err) {
      if (i === attempts) throw err;
      await new Promise((r) => setTimeout(r, delayMs * i));
    }
  }
}

await waitForDb();
```

Linear backoff, ten tries, then it gives up and crashes, which is the right thing to do. Let the orchestrator restart you. A process that fails fast and loud is much easier to debug than one that hangs forever being polite.

I think of the compose healthcheck as the thing that makes local dev and CI pleasant, and the in-app retry as the thing that makes production survivable. You want both. They're not redundant, they're covering different failure modes.

## Debugging when it still doesn't work

If `api` never starts, run `docker compose ps` and look at the status column. You'll see `(healthy)`, `(unhealthy)` or `(health: starting)`. To see why a check failed:

```bash
docker inspect --format '{{json .State.Health}}' <container_name>
```

That prints the last few check outputs, including stderr. Nine times out of ten it's a typo in the user or database name, or a `start_period` that's too short for a cold volume.

One more thing that bit me: if you change the Postgres env vars after the volume already exists, nothing happens. The init only runs on an empty data directory. So your healthcheck is checking for a user that was never created. `docker compose down -v` nukes the volume and fixes it (and also deletes your data, so maybe don't do that on anything you care about).

## The takeaway

Add a `healthcheck` to every service that others depend on, switch `depends_on` to the long form with `condition: service_healthy`, run migrations as a one-shot service, and keep a connection retry in your app code. Delete the `sleep 10` from your entrypoint. It's been there since 2019 and it knows what it did.
