---
name: weond-routing
description: Write weond.json and change the traffic settings of a Weond project. Use it for redirects, rewrites, response headers, a base path, moved pages and maintenance mode.
---

# Routing on Weond

## weond.json, part of the deployment

The file lies in the root of the project. `wec dev` follows the same rules, so test there first.

```json
{
  "redirects": [{ "source": "/old", "destination": "/new", "permanent": true }],
  "rewrites": [{ "source": "/api/:path*", "destination": "/v1/:path*" }],
  "headers": [{ "source": "/assets/:path*", "headers": [{ "key": "Cache-Control", "value": "public, max-age=3600" }] }]
}
```

`basePath` serves the app under a prefix. Redirects run first and keep the query string, then the first matching rewrite applies, also when a file exists at the old path. A rule that cannot work stops the deployment, and the build log says why. `Set-Cookie`, `Location` and `Content-Length` cannot be set here.

A browser feature that is refused on the live site, or an iframe that stays empty, is covered by `weond-browser-permissions`.

## The live site, without a deployment

```bash
wec traffic get -p my-app
wec traffic redirects -p my-app --redirects '[{"source": "/old/:rest*", "destination": "/new/:rest*", "status": 308, "enabled": true}]'
wec traffic maintenance -p my-app --enabled true --message "Back at 10:00."
```

These run before the rules of `weond.json`, count within seconds and are not changed by a rollback. A list replaces the one that was there: read it first and send all entries. Maintenance mode answers visitors with status 503 and pauses cron jobs, so ask the person before you turn it on.

Use `weond.json` for rules that belong to the code, and the live settings for quick or temporary changes.

Details: https://docs.weond.com/routing-config.md
