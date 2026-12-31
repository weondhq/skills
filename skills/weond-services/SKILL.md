---
name: weond-services
description: Connect a database or another outside service to a Weond project. Use it for Supabase, Upstash Redis, Resend and Sentry, for any other database such as Neon, Postgres or MongoDB, and for database branches in pull requests.
---

# Databases and services on Weond

Weond does not run databases. It connects services of other companies and writes their keys into the projects you choose.

## Services with a connection of their own

| Service | Variables it adds |
| --- | --- |
| Supabase | `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` |
| Upstash Redis | `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` |
| Resend | `RESEND_API_KEY`, `RESEND_FROM_EMAIL` |
| Sentry | `SENTRY_DSN` |

The person connects the account once at https://weond.com/go/plugins. Then:

```bash
wec plugins list -p my-app
wec plugins resources supabase
wec plugins bind supabase --project my-app --resource <resource-id> --environments production,preview
wec deploy my-app --wait
```

`wec plugins sync <binding-id>` fetches changed keys. `wec plugins unbind <binding-id>` ends the connection. Ask first, because the app loses its database.

The service role key of Supabase skips all access rules. Use it on the server only.

## Any other database

1. The person saves the connection address as a variable in their own terminal: `wec env set DATABASE_URL --value-stdin -p my-app -e production`.
2. A backend reaches public addresses on ports 80 and 443. Open the port of the database for its host:

```bash
wec firewall outgoing -p my-app
wec firewall set-outgoing -p my-app --only-listed false --rules '[{"host": "db.example.com", "ports": [5432]}]'
```

The list replaces the one that was there.

3. Choose a region in the EU for the database, because backends run there. Every query crosses the distance.
4. Use a pooled connection. A backend that wakes up opens its connections again.
5. Run migrations in the release command, so they finish before traffic moves: `wec settings set -p my-app --release-command "npx prisma migrate deploy"`.

A static site has no server, so it can only use a service that is made for browsers, such as Supabase with row level security.

Details: https://docs.weond.com/plugins.md
