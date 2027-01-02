---
title: "Zero-Downtime Deploys with Docker Compose and Nginx"
subtitle: "A blue-green setup for a single server: two app containers, one Nginx, and a deploy script you can read in one sitting."
tags: [devops, docker, nginx, docker-compose, deployment]
---

Every self-hosted deploy I've done has had the same moment: you run `docker compose up -d`, the old container dies, the new one boots, and for a few seconds your users get a 502. Nobody notices at 2pm. Everybody notices at the end of the month when the billing run is going.

You don't need Kubernetes to fix this. If you've got one server and a Compose file (lowkey most of us do), a blue-green setup with Nginx gets you zero-downtime deploys with maybe 40 lines of config and a small shell script. Here's what I'd do.

## The idea

Run two copies of your app, called blue and green. Nginx sends traffic to whichever one is "live". To deploy, you start the idle one on the new image, wait until it's actually healthy, flip Nginx over to it, then stop the old one. Nginx reload is graceful: in-flight requests on old workers finish, new requests go to the new upstream. No dropped connections.

That's the whole trick. The rest is plumbing, and the plumbing is where people get bitten.

## The Compose file

```yaml
services:
  nginx:
    image: nginx:1.27
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
    depends_on:
      - app-blue
      - app-green

  app-blue:
    image: myapp:${BLUE_TAG:-latest}
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/healthz"]
      interval: 5s
      timeout: 2s
      retries: 5
      start_period: 10s

  app-green:
    image: myapp:${GREEN_TAG:-latest}
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/healthz"]
      interval: 5s
      timeout: 2s
      retries: 5
      start_period: 10s
```

Two things here. First, the healthcheck is not optional. Without it you're flipping traffic to a container that's "running", which in Docker terms only means the process started. It says nothing about whether your app finished connecting to Postgres. Second, I'm using `wget` because slim images often have it and not `curl`. Use whatever exists in your image.

(And yes, `depends_on` with just names only waits for the containers to start. That's fine for Nginx here, because of the next section.)

## The Nginx side

Keep the active upstream in its own tiny file so the deploy script can rewrite it without touching anything else.

```nginx
# nginx/conf.d/upstream.conf
upstream app {
    server app-blue:3000;
}
```

```nginx
# nginx/conf.d/default.conf
server {
    listen 80;

    location / {
        proxy_pass http://app;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_next_upstream error timeout;
    }
}
```

One gotcha that cost me an embarrassing amount of time once: Nginx resolves upstream hostnames when it loads the config, not per request. If `app-green` isn't running when Nginx starts or reloads, Nginx refuses to start with "host not found in upstream". That's why the upstream file only ever names one server, the live one, and why both containers should exist (even if one is idle) before you reload. Skill issue on my part, but it's a very common one.

## The deploy script

The flow: figure out which color is live, pick the other, start it on the new tag, wait for healthy, rewrite the upstream, reload, stop the old one.

```bash
#!/usr/bin/env bash
set -euo pipefail

NEW_TAG="$1"
UPSTREAM=nginx/conf.d/upstream.conf

if grep -q "app-blue" "$UPSTREAM"; then
  LIVE=blue; IDLE=green
else
  LIVE=green; IDLE=blue
fi

echo "live=$LIVE, deploying $NEW_TAG to $IDLE"

export "${IDLE^^}_TAG=$NEW_TAG"
docker compose up -d --no-deps "app-$IDLE"

# wait until the healthcheck says healthy (max ~60s)
for i in $(seq 1 30); do
  status=$(docker inspect --format '{{.State.Health.Status}}' \
    "$(docker compose ps -q "app-$IDLE")")
  [ "$status" = "healthy" ] && break
  sleep 2
done

if [ "$status" != "healthy" ]; then
  echo "app-$IDLE never became healthy, aborting. $LIVE is still serving."
  docker compose stop "app-$IDLE"
  exit 1
fi

printf 'upstream app {\n    server app-%s:3000;\n}\n' "$IDLE" > "$UPSTREAM"
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload

# give in-flight requests a moment, then retire the old one
sleep 10
docker compose stop "app-$LIVE"
```

A few notes on this, because the script is where I'd argue with myself.

The `nginx -t` before the reload matters. If you wrote a broken config, `-t` fails and `set -e` stops the script before the reload, so traffic keeps flowing to the old container. The failure mode of the deploy is "nothing happened", which is exactly what you want at 5pm on a Friday. (You shouldn't deploy on Friday. We all do.)

The `sleep 10` is crude. Nginx's graceful reload already lets old workers finish their requests, so for normal API traffic you could drop it. I keep it because I have some endpoints that hold connections open for a while. If yours are longer than that, make the number bigger, or better, make sure your app handles SIGTERM properly and drains on its own when `docker compose stop` sends it. Docker waits 10 seconds by default before SIGKILL, and you can raise it with `stop_grace_period`.

## Rollback is the same script

Here's the part I like most. The old container is stopped, not removed, and its image is still on disk. Rolling back is just running the script again with the previous tag. Blue-green turns "undo" into "deploy the old thing", which is a path you've already tested.

If you want the fast version, skip the stop for a while: leave the old color running but idle, and a rollback is a one-line upstream rewrite and a reload. It costs you the memory of a second container. On a small box I'd stop it; on a beefy one I'd keep it around for an hour.

## Things this does not fix

Database migrations. Both versions of your app can be live at the same time for a few seconds, and both talk to the same database. So every migration has to work with the old code and the new code. Add columns before you use them, stop using columns before you drop them. That's the expand and contract dance, and no amount of Nginx will save you from a `DROP COLUMN` that the old container still reads.

Also: sessions held in memory, WebSocket connections (those get cut when you stop the old container, so clients need to reconnect), and background workers. If your app also runs a queue consumer, two copies may briefly consume from the same queue. Most queues handle that fine. Some of your jobs might not. Check before you find out the hard way.

And honestly, this is a single-host answer. The Nginx box is now the single point of failure, and I don't have a clean story for that without adding a second host and a load balancer in front, at which point you're halfway to an orchestrator anyway.

## The takeaway

If your deploys currently drop requests, start with two things: a real healthcheck, and a script that only flips traffic after the new container reports healthy. Everything else here is decoration around those two.
