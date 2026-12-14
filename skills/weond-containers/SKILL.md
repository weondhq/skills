---
name: weond-containers
description: Configure and deploy full-stack SSR apps, backend APIs, Dockerfiles, and background workers on gVisor-isolated Weond Engines containers.
---

# Weond Engines (Isolated Containers)

Use this skill when deploying a backend API, SSR application (Next.js, Nuxt, SvelteKit, Remix), Node.js, Bun, Python (FastAPI, Django, Flask), Go, Rust, Laravel, or custom Dockerfile to Weond.

## Container Requirements

1. **Bind address:** Listen on `0.0.0.0` using the `PORT` environment variable (default `8080` or the port configured in project settings). Never bind exclusively to `127.0.0.1`.
2. **Healthcheck:** Expose a fast HTTP `200` endpoint (such as `/healthz` or `/`) so deployments pass readiness checks quickly.
3. **Isolation:** Every container runs inside a per-project Docker container isolated with gVisor (`runsc`), dropped Linux capabilities, and `no-new-privileges`.
4. **Release commands:** Run database migrations safely before cutover using `--release-command`:
   ```bash
   weonc settings set -p my-api --port 8080 --healthcheck-path /healthz --release-command "npm run migrate"
   ```
5. **Background workers:** For queue consumers or long-running processes without an HTTP server:
   ```bash
   weonc workers enable -p my-worker --start-command "node worker.js"
   weonc workers status -p my-worker
   ```

## Container Plan Tiers

- **Vibe ($5/mo):** 1 isolated container (`level-nano`: 256 MiB RAM, 0.25 vCPU). Automatically stops after 15 minutes with no HTTP traffic and wakes transparently on the next incoming request.
- **Pro ($15/mo):** Up to 2 isolated containers (`level-spark`: 512 MiB RAM, 0.5 vCPU each).
- **Team ($49/mo):** Up to 6 isolated containers (`level-core`: 1 GiB RAM, 1 vCPU each) plus PR preview containers.
- **Scale ($199/mo):** Up to 15 isolated containers (`level-pulse`: 2 GiB RAM, 2 vCPU each).
