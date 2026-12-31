---
name: weond-draft-mode
description: Show unpublished content of a CMS on a Weond site. Use it to set up previews for Sanity, Contentful or another CMS, create a draft link, embed the preview in a studio, and keep drafts out of the cache.
---

# Draft Mode on Weond

Draft Mode lets editors open unpublished content on the real site. Visitors keep seeing the published version, and drafts are never cached for them. It needs a backend, because the server decides what to show.

## Turn it on

```bash
wec drafts get -p my-app
wec drafts set -p my-app --provider sanity --allowed-origins https://studio.example.com
```

The provider is `generic`, `sanity` or `contentful`. The origins, up to 10, may show the site in a frame. The secret is printed once: the person runs this in their own terminal and saves it in the CMS.

## Read it in the app

While Draft Mode is on, the server receives `X-Weond-Draft-Mode: 1`. Weond removes this header when a visitor sends it, so it can be trusted.

```ts
const isDraft = request.headers.get('x-weond-draft-mode') === '1';
```

Ask the CMS for drafts only when `isDraft` is true, with a token that stays on the server.

## Open a draft

```bash
wec drafts link -p my-app --host www.example.com --path /blog/my-post
```

The link sets a signed cookie for this project and host. `/__weond_draft/disable?redirect=/` ends it. If your production pages are cached at the edge, use a preview address as the host.

`wec drafts disable -p my-app` turns it off for everybody. Ask first.

The Draft Mode settings of the project in the dashboard show the address that belongs into the CMS.
