---
name: weond-frameworks
description: Get a repository to build on Weond. Use it to detect the framework, set build command, output folder, root directory of a monorepo, runtime version or port, to choose between a static site and a backend, and to fix a build that fails or an empty page after it.
---

# Build settings on Weond

## What Weond would do

```bash
wec repos inspect acme/shop
wec repos inspect acme/shop --root-dir apps/web --branch main
```

Compare the answer with the repository before you change anything.

| Stack | Runs as |
| --- | --- |
| Vite, React, Vue, Svelte | Static site |
| Next.js, Astro, SvelteKit, Remix, Nuxt | Static site when exported, backend when rendered on a server |
| Express, NestJS, Bun, Deno, Python, PHP, Ruby, Java, .NET, Go, Rust, Elixir | Backend |
| Anything else | Backend, with a `Dockerfile` |

Static sites are free on every plan. Backends start with Pro, or run on prepaid credit on Free and Vibe. If a site does not need a server, prefer the static export.

## Change the settings

```bash
wec settings get -p my-app
wec settings build -p my-app --root-dir apps/web --build-command "npm run build" --output-dir dist
wec settings set -p my-app --port 8080 --healthcheck-path /healthz
```

- **Monorepo:** set the root directory to the app. Weond looks under `apps/*`, `services/*` and `packages/*`.
- **Build only when it matters:** `--ignored-paths` skips a build when only those paths changed.
- **Lockfile:** commit it, so that every build installs the same versions.

## The build fails

1. `wec logs <project>` and read from the first error, not the last line.
2. Compare the runtime version in the log with the one that the project expects, for example in `engines` or `.python-version`.
3. A file is missing on Weond but exists locally: letter case in the import, or the file is in `.gitignore`.
4. A variable is missing: the log lists the names that the code reads and the project does not define. Only public names and those allowed with `wec env use-in-builds` exist during the build.
5. An old cached step: `wec deployments redeploy <deployment-id> --no-cache`.

## The build works but the page is empty or 404

- The output folder is wrong. `wec deployments files <deployment-id>` lists what was built.
- The app was built with another base path.
- Without a `404.html`, every path serves `index.html`, as single page apps need. With one, unknown paths show it.

Details: https://docs.weond.com/frameworks.md
