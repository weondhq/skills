---
name: weond-caching
description: Fix visitors who see an old page, picture or file after a deployment on Weond, and make a site faster at the edge. Use it for stale content, cache rules, refreshing one page or tag after a content change, and image compression.
---

# Caching on Weond

Weond CDN keeps static files and cacheable answers in 119+ locations. A deployment or rollback clears the old cache by itself, so a normal release needs no extra step.

## Keep a path longer

```bash
wec traffic get -p my-app
wec traffic cache-rules -p my-app --rules '[{"source": "/images/*", "cdnSeconds": 86400, "browserSeconds": 3600, "enabled": true}]'
```

- The list replaces the one that was there. Read it first and send all entries.
- `"off": true` in place of the seconds never caches a path.
- Answers that set a cookie, and answers to requests with a cookie or a login, are never shared.
- A long `browserSeconds` cannot be taken back: browsers keep the file until it ends. Use it for files whose name changes with their content.

## Refresh one page after a content change

Page caching needs a secret of 32 to 256 characters that the person chooses. They run this in their own terminal, where `-` reads the secret from the input:

```bash
wec settings page-cache -p my-app --enabled true --secret -
wec cache clear -p my-app --secret - --path /pricing
wec cache clear -p my-app --secret - --tag products
```

A CMS can do the same over HTTP: https://docs.weond.com/caching-images.md

## Images

```bash
wec settings images -p my-app --enabled true --quality 80 --allowed-origins https://cdn.example.com
```

## Visitors see an old version

1. `wec deployments list -p my-app`: is the new deployment live, or is it staged?
2. Look at the headers with `curl -sI https://example.com/path`. `Cache-Control` shows whether the browser may keep it.
3. If a rule keeps the path too long, change it. If the file has a fixed name, give it a new one.
4. If nothing is cached at all, check the firewall. While rate limits, blocked countries or own rules are on, every request goes to the origin.
