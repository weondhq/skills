---
name: weond-live-config
description: Use Weond Live Config for feature flags, a maintenance switch, banner texts and other small settings that change without a deployment. Use it to create a store, connect a project, read values in code, change items or go back to an earlier version.
---

# Live Config on Weond

A store holds small values that apps read often and people change rarely. A change reaches running apps within 10 seconds. For data that changes with every visitor, use a database.

## Set it up

```bash
wec config create flags
wec config connect flags --project my-app
wec config set flags new-checkout false
wec deploy my-app --wait
```

The deployment after `connect` gives the project the variable `LIVE_CONFIG`, an address with a read token in it. Read it on the server only. Never copy it into a variable that reaches the browser, such as `NEXT_PUBLIC_*`.

The app reads a value with a normal HTTP request on the server: the path `/item/<key>` below the address returns one value or 404, `/items` returns all. The `token` in the address goes into the `Authorization` header as a bearer token. Do not cache the answer, and give each flag a default in the code for the case that the read fails.

## Change values

A value is JSON: `true`, `42`, `"text"` or `{"a": 1}`.

```bash
wec config items flags
wec config set flags new-checkout true
wec config change flags --items '[{"operation": "upsert", "key": "beta", "value": true}, {"operation": "delete", "key": "old"}]'
wec config unset flags old
```

`change` saves everything together or nothing. Before you change a value that visitors notice, say what will happen and ask.

## Go back

Each change makes a version, and the last 20 are kept. `wec config get flags` shows them and `wec config restore flags <version>` brings one back.

## Local development

The person creates a read token with `wec config create-token flags "local development"` and saves the address it prints as `LIVE_CONFIG` in their local environment file.

## Limits

One store on Free and 10 on paid plans, 512 KB each, 60 changes a minute. Do not keep passwords or keys here, use environment variables.
