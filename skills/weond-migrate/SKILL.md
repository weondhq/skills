---
name: weond-migrate
description: Move a project from Vercel, Netlify, Render, Railway, Heroku or another host to Weond. Use it to check what will not carry over, import vercel.json or netlify.toml, move variables, jobs and domains, and switch DNS without downtime.
---

# Move a project to Weond

Keep the old host running until the new site is checked. Nothing here needs downtime.

## 1. Check what does not carry over

Look for these in the repository and tell the person before you start:

- **Edge Runtime:** remove `export const runtime = 'edge'`. Server code runs as a normal process in a container.
- **Functions of the old host:** Weond has no function runtime. A server framework runs as it is. Single function files need a small server around them.
- **Storage of the old host:** there is no database and no file storage on Weond. Keep the database where it is, or use Supabase, Neon or Upstash, and an S3 compatible store for files.
- **Files on the disk:** a backend loses them with every deployment and after sleep.
- **Regions:** backends run in the EU. Static files are served from 119+ locations.
- **Mail over SMTP:** the ports are closed. Use the HTTP API of a mail service.

## 2. Create the project

```bash
wec repos inspect acme/shop
wec create --repo acme/shop --name shop --branch main --link
```

Weond takes build commands, output folder, variable names and cron jobs from `vercel.json` or `netlify.toml`. Redirects and headers are only listed: write them into `weond.json`, see `weond-routing`.

A server needs a start command that listens on `0.0.0.0` and the given port, a light health path, and migrations in the release command. See `weond-containers`.

## 3. Move the rest

- **Variables:** the person exports them from the old host and pastes them at https://weond.com/go/environment-variables with "Paste .env". Do not read the values into the chat.
- **Packages:** `@vercel/analytics` becomes `@weond/analytics`, `@vercel/speed-insights` becomes `@weond/speed-insights`, `@vercel/og` becomes `@weond/ogimage`.
- **Cron jobs:** `wec crons list -p shop` and add what is missing.

## 4. Check on the weond.app address

Open pages, API routes, sign-in and webhooks on `https://<slug>.weond.app`. Sign-in providers and webhook senders need the new address in their settings.

## 5. Switch the domain

1. A few hours before, lower the TTL of the DNS records.
2. `wec domains add example.com -p shop` and set the records that it prints. See `weond-domains`.
3. Watch `wec logs shop --runtime` and `wec analytics shop` for a day.
4. Only then the person removes the project on the old host.

Details: https://weond.com/blog/migrating-from-vercel-to-weond
