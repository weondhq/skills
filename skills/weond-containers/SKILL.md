---
name: weond-containers
description: Run backends on Weond Engines. Use it for APIs, server rendered apps (Next.js, Nuxt, SvelteKit, Remix), Node.js, Bun, Python, Go, Rust, PHP, Ruby, Java, custom Dockerfiles, database migrations on release, and background workers such as bots and queue consumers.
---

# Run backends on Weond Engines

Use this skill when an app needs a server process after the build. If the build only produces static files, use `weond-deploy` alone.

Each backend runs in its own Weond Sandbox container (`linux/amd64`), without root rights. Weond detects the framework, or uses the `Dockerfile` of the repository.

## What the app has to do

1. **Listen on `0.0.0.0:$PORT`.** `PORT` is 8080 by default. A server bound to `127.0.0.1` cannot be reached.
2. **Answer a health check.** Traffic moves to a new release after the health check answers.
3. **Keep data somewhere else.** The disk is cleared on every deployment and after sleep. Use a database or an object store.

```bash
wec settings set -p my-api --port 8080 --healthcheck-path /healthz
wec settings set -p my-api --release-command "npm run migrate"
wec deploy my-api --wait
wec logs my-api --runtime --follow
```

The release command runs before traffic moves, which suits database migrations.

## Sleep

A backend stops after 5 minutes without requests, and the next request starts it again. That first answer takes a little longer. Timers and queue consumers inside a web server stop with it, so run those as a background worker or a cron job.

## Background workers

For bots, queue consumers and other processes without a port:

```bash
wec workers enable -p my-worker --start-command "node worker.js"
wec workers status -p my-worker
```

A worker does not sleep. Finish the current job on `SIGTERM`. `wec workers disable -p my-worker --port 8080` makes it a web service again.

For a task that runs on a schedule and then ends, add a cron job. Times are in UTC unless you add a time zone:

```bash
wec crons add nightly "0 0 * * *" /api/cron -p my-api --time-zone Europe/Berlin
```

## Outgoing connections

A backend can reach public addresses on ports 80 and 443. Open any other port for the host that needs it, such as a database:

```bash
wec firewall set-outgoing -p my-api --only-listed false --rules '[{"host": "db.example.com", "ports": [5432]}]'
```

The list replaces the one that was there before. `wec projects get` shows it.

## Plans and cost

| Plan | Backends | Size of each |
| --- | --- | --- |
| Free, Vibe | Only with prepaid credit, from $10 | 1 vCPU, 2 GiB |
| Pro | Unlimited, within its 20 projects | 1 vCPU, 2 GiB |
| Custom | By agreement | 2 vCPU, 2 GiB |

- Pro includes 250 GiB-hours of memory, 25 vCPU-hours and 40 GB of outgoing traffic a month.
- Above that, credit pays $0.013 per GiB-hour, $0.10 per vCPU-hour and $0.08 per GB.
- Memory of a web backend is counted only while it handles requests. An open WebSocket or stream counts as a request.
- A background worker is counted the whole time it runs, about 1,460 GiB-hours a month. On Pro that takes about $16 of credit a month for one worker. Tell the person before you turn one on.

Details: https://developers.weond.com/containers.md and https://developers.weond.com/background-engines.md
