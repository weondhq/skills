---
name: weond-ogimage
description: Create social preview images (Open Graph images) with @weond/ogimage in Next.js, Hono, Node or Deno. Use it for link previews with a title, article or product cards, custom JSX designs, fonts and emoji, or to replace @vercel/og.
---

# Social preview images with @weond/ogimage

The images are drawn in your own backend, 1200 by 630 pixels, as PNG or SVG. A font is included.

```bash
npm i @weond/ogimage
```

```ts
import { imageHandler } from '@weond/ogimage';
import { titleCard } from '@weond/ogimage/templates';

export const GET = imageHandler((request: Request) => {
  const title = new URL(request.url).searchParams.get('title') ?? 'Hello';
  return titleCard({ title, site: 'example.com' });
});
```

This is a complete Next.js route, for example `app/og/route.ts`. Put its full address into the `og:image` tag of the page.

| Card | Options |
| --- | --- |
| `titleCard` | `title`, `description` |
| `articleCard` | `title`, `section`, `author`, `avatar`, `date` |
| `productCard` | `name`, `description`, `price`, `image` |

All cards take `site`, `logo`, `theme`, `background`, `color` and `accent`. For your own design return JSX. Function components work, hooks do not.

## Watch out for

- **Cache:** images are not cached by default. For public ones pass `{ headers: { 'Cache-Control': 'public, max-age=86400' } }` as the second argument.
- **Text from the address:** anybody can write into `?title=`. Look the title up by an id where that matters.
- **Languages:** Chinese, Japanese, Korean and Arabic need a font in `fonts`, or `fallbackFonts: 'google'`, which sends the characters to Google Fonts.
- **Emoji** are downloaded from cdn.jsdelivr.net. `emoji: false` leaves them out.
- **Standalone Next.js:** add `./node_modules/@resvg/resvg-wasm/index_bg.wasm` to `outputFileTracingIncludes` for the route.
- **Static sites** have no route that runs. Draw the images during the build instead.

After a deployment, `wec deployments open-graph <deployment-id> --path /blog/my-post` shows what a link will look like.

Details: https://docs.weond.com/ogimage.md
