---
name: weond-firewall
description: Protect a Weond project. Use it to block addresses or countries, limit requests, stop AI or SEO crawlers, write firewall rules, react to an attack, allow a request that was refused with 403, or restrict where a backend may connect to.
---

# Firewall on Weond

Protection against SQL injection, cross-site scripting, path traversal, exposed files, known exploits and attack tools is always on, on every plan. It reads addresses and headers, not the content of forms, so the app still has to check its input.

Read the current settings first, because a list replaces the one that is there:

```bash
wec projects get -p my-app --json
wec analytics security -p my-app --range 7d
```

## Under attack

```bash
wec firewall set -p my-app --attack-mode true
wec firewall set -p my-app --rate-limit 300
```

Attack mode shows every visitor a short check. API clients and webhooks cannot pass it, so say that before you turn it on, and turn it off when the attack is over.

## Decide who gets in

```bash
wec firewall set -p my-app --block-ips 203.0.113.7,198.51.100.0/24
wec firewall set -p my-app --block-countries KP,RU --bots strict
wec firewall managed-rules -p my-app --rules '{"login-guessing": "block", "ai-training": "log"}'
```

| Ready-made rule | Effect |
| --- | --- |
| `login-guessing` | 10 attempts a minute from one address on login pages |
| `wordpress-probes` | Refuses robots that look for WordPress. Not for sites that run it |
| `ai-training` | Blocks crawlers that train models |
| `ai-assistants` | Blocks AI search. The site then disappears from those answers |
| `seo-crawlers` | Blocks SEO tools, not search engines |

These options need Pro or Custom.

## Own rules

Free and Vibe have 5 rules per project, Pro and Custom 20. The action is `block`, `challenge`, `log` or `allow`.

```bash
wec firewall set -p my-app --rules '[{"id": "r1", "name": "Block admin", "enabled": true, "action": "block", "matchAll": true, "conditions": [{"field": "path", "op": "starts_with", "value": "/admin"}]}]'
```

Start with `log`, look at the matches, then switch to `block`.

## A good request gets 403

Add the path as an exception. Everything below it is included, so keep it narrow:

```bash
wec firewall exceptions -p my-app --paths /api/search
```

## Outgoing connections of a backend

```bash
wec firewall outgoing -p my-app
wec firewall set-outgoing -p my-app --only-listed true --rules '[{"host": "db.example.com", "ports": [5432]}]'
```

## Good to know

- While a rate limit, blocked countries, strict bots, own rules or crawler rules are on, every request goes to the origin and nothing is cached at the edge. Mention this, because the site gets slower for visitors far from Europe.
- Ask the person before you change anything here. A wrong rule locks visitors out.

Details: https://docs.weond.com/firewall.md
