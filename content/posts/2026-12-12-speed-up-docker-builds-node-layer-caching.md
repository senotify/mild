---
title: "How to Speed Up Docker Builds for Node.js with Layer Caching"
subtitle: "Why your Docker build reinstalls every dependency on each commit, and the small Dockerfile changes that make rebuilds take seconds."
tags: [devops, docker, nodejs, ci-cd]
---

If your Docker build runs `npm install` on every single commit, even when you only fixed a typo in a log message, your Dockerfile is working against you. I've watched people stare at a spinner for four minutes to ship a one-line change and just accept it as the cost of doing business. It isn't. Docker layer caching for Node.js is one of those fixes that takes ten minutes and pays you back every day.

## The cache is just a chain of "did anything change?"

Every instruction in a Dockerfile produces a layer. Docker caches each layer and reuses it if the instruction and its inputs are identical to last time. The catch: the moment one layer is invalidated, every layer after it is rebuilt too. The cache is a chain, and a broken link throws away everything downstream.

Here's the Dockerfile I see most often, and I've written it myself more than once:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY . .
RUN npm ci
RUN npm run build
CMD ["node", "dist/server.js"]
```

Looks fine. Works fine. And it reinstalls every dependency whenever any file in your repo changes, because `COPY . .` includes your source code, and the source changes with every commit. The `npm ci` layer comes after it, so it's invalidated every time. Docker isn't being dumb here, it's doing exactly what you asked.

## Copy the manifest first, the source second

The fix is to copy only the files that decide what gets installed, run the install, and then copy the rest.

```dockerfile
FROM node:22-alpine
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

CMD ["node", "dist/server.js"]
```

Now the `npm ci` layer only depends on `package.json` and the lockfile. Change a source file, and Docker reuses the install layer and only redoes the copy and build. Change a dependency, and it reinstalls, which is what you want. This one reorder is most of the win. Honestly, if you do nothing else from this post, do this.

(Yes, you need the lockfile in there. Without it, `npm ci` fails, and `npm install` would happily resolve different versions each time, which is a different kind of 3am problem.)

## Add a .dockerignore, because COPY . . is greedy

`COPY . .` copies everything in the build context, including `node_modules` from your laptop, `.git`, local `.env` files, and that `coverage/` folder from a test run last Tuesday. Two problems: it bloats the context Docker has to send to the daemon, and any change in those folders can invalidate your cache.

```text
node_modules
npm-debug.log
.git
.env*
coverage
dist
Dockerfile
.dockerignore
```

Ignoring `node_modules` matters most. If you copy your host's `node_modules` over the freshly installed ones, you can end up shipping native modules compiled for macOS into a Linux container. That bug lives rent free in my head, because it only shows up at runtime and the error message is useless.

## Cache mounts: keep the npm cache between builds

Layer caching helps when the lockfile hasn't changed. When it has changed (you bumped one package), Docker reinstalls everything from scratch, downloading all the tarballs again. BuildKit has a way around this: cache mounts.

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine
WORKDIR /app

COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci

COPY . .
RUN npm run build

CMD ["node", "dist/server.js"]
```

The `--mount=type=cache` line gives that `RUN` step a persistent directory that survives between builds, without baking it into the image. So even when the layer is invalidated, npm finds most packages already downloaded in `/root/.npm` and skips the network. BuildKit is the default builder in current Docker versions, so you usually don't have to enable anything.

One caveat: the cache lives on the machine that builds. On your laptop, great. On an ephemeral CI runner that starts fresh every job, there's nothing to reuse unless you persist it somehow, which brings us to the part everyone forgets.

## CI runners start with an empty cache

You can write a perfect Dockerfile and still get slow CI builds, because a fresh runner has never seen your layers. Locally the cache is warm. In CI it's a blank slate every time. ngl, this is where most "but it's fast on my machine" confusion comes from.

You have a few options. The one I'd probably reach for first is pulling a previous image and telling the builder to use it as a cache source:

```bash
docker buildx build \
  --cache-from type=registry,ref=registry.example.com/myapp:buildcache \
  --cache-to type=registry,ref=registry.example.com/myapp:buildcache,mode=max \
  -t registry.example.com/myapp:latest \
  --push .
```

This stores the cache in your registry as a separate tag and reads it back on the next run. `mode=max` exports cache for all layers, including intermediate ones from multi-stage builds, instead of only the final image. It uses more registry space, so keep an eye on that. Some CI systems have their own cache storage that can also work, and your mileage may vary depending on how big your layers are and how fast the transfer is. Sometimes pulling a huge cache takes nearly as long as rebuilding. I'd measure before assuming.

## Multi-stage builds keep the final image small

Smaller images aren't strictly a caching topic, but they're closely related, so quick mention. Your build needs dev dependencies (TypeScript, bundlers). Your runtime doesn't. A multi-stage build lets you compile in one stage and copy only the output to a clean one:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build

FROM node:22-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

The runtime stage installs only production dependencies and copies the compiled `dist` folder. No TypeScript compiler, no test libraries, no source files. The image is smaller, pulls faster on deploy, and has less stuff for a vulnerability scanner to yell about. The `USER node` line is a free security win too, since the official Node images ship with that unprivileged user already.

## Things that quietly break your cache

A few gotchas I'd check if builds are mysteriously slow:

- `ARG` values or timestamps used early in the Dockerfile. If you pass `--build-arg BUILD_DATE=$(date)` and it's used before your install step, every build is a cache miss. Put volatile args as late as possible.
- `COPY . .` before the install step. The classic. Worth grepping your repos for it.
- Running `apt-get update` and `install` in separate `RUN` lines, which can leave you with a stale package index cached forever. Keep them in one `RUN`.
- Unpinned base images. `node:22-alpine` moves when new patch versions ship, which invalidates everything. That's sometimes what you want (security patches), just know it's why your cache dropped on a Monday.

You can see what Docker is doing with `docker buildx build --progress=plain .`, which prints `CACHED` next to each reused step. When a build is slow, find the first step that isn't `CACHED` and ask what changed above it. That's the whole debugging method.

## What I'd do first

Reorder your Dockerfile so the manifest and lockfile get copied and installed before the source, and add a `.dockerignore`. That's maybe ten minutes of work and usually cuts most of the time. Cache mounts and registry cache are worth it after that, but only once you've measured that installs are still your bottleneck. I still don't have a clean answer for huge monorepos where one lockfile changes constantly, so if you've got a trick there, I'm all ears.
