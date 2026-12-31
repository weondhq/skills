---
name: weond-variables
description: Find out why an app on Weond does not see an environment variable, and manage variables and secrets with wec env. Use it to set, import, pull or restore variables, to give a build a secret such as a private npm token, and to replace a leaked key.
---

# Environment variables on Weond

A project has three environments: production, preview and development. A change counts from the next deployment.

```bash
wec env list -p my-app -e production
wec env set API_URL https://api.example.com -p my-app -e production
wec env rm OLD_FLAG -p my-app -e production
wec env pull .env.local -p my-app -e development
```

## Secrets

- A value for production or preview cannot be read again by anybody. The list shows a fingerprint of 12 characters and a date. The same value has the same fingerprint within a project, so compare those to see whether two environments share a value.
- Never ask for a secret in the chat. Give the person this command for their own terminal, where they paste the value and end with Enter and Ctrl+D:

```bash
wec env set STRIPE_KEY --value-stdin -p my-app -e production
```

- `wec env pull` downloads development values only. Check that `.env.local` is in `.gitignore`.

## Which value reaches what

- Names that start with `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `ASTRO_PUBLIC_`, `EXPO_PUBLIC_` or `GATSBY_` end up in the browser. Never put a secret there.
- Every other value reaches a backend when it starts, not the build. If a build needs one, such as a token for a private registry, allow it by name:

```bash
wec env use-in-builds NPM_TOKEN -p my-app
wec env build-keys -p my-app
wec env not-in-builds NPM_TOKEN -p my-app
```

- `PORT` and `HOST` are set by Weond. Names that start with `WEOND_`, `BUILD_RUNNER_`, `LD_` or `DYLD_` are reserved.

## When something is wrong

- **The app does not see a value:** check the environment, then deploy again. The build log lists variables that the code reads but the project does not define.
- **The build fails because of a secret key in public files:** the output contains a real key. Move it to the server side and replace the key at its provider.
- **A key leaked:** the person creates a new one at the provider, saves it here, deploys, checks the app, then revokes the old one.
- **A wrong value was saved:** `wec env history -p my-app` lists earlier values by fingerprint, and `wec env restore <entry-id> -p my-app` brings one back.

Details: https://docs.weond.com/env-vars.md
