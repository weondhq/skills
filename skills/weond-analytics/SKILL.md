---
name: weond-analytics
description: Add first-party Web Analytics (@weond/analytics) and Real-User Speed Insights (@weond/speed-insights) to Next.js, React, and vanilla web apps deployed on Weond.
---

# Weond Web Analytics & Speed Insights

Use this skill when adding privacy-focused visitor analytics, custom event tracking, or Core Web Vitals (LCP, INP, CLS, FCP, TTFB) monitoring to a Weond project.

## Install Packages

```bash
npm i @weond/analytics @weond/speed-insights
```

## Next.js (App Router)

Render both components in `app/layout.tsx`:

```tsx
import { Analytics } from "@weond/analytics/next";
import { SpeedInsights } from "@weond/speed-insights/next";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        {children}
        <Analytics />
        <SpeedInsights />
      </body>
    </html>
  );
}
```

## React (Vite / SPA)

```tsx
import { Analytics } from "@weond/analytics/react";
import { SpeedInsights } from "@weond/speed-insights/react";
```

## Vanilla / Other Frameworks

```ts
import { inject } from "@weond/analytics";
import { injectSpeedInsights } from "@weond/speed-insights";

inject();
injectSpeedInsights();
```

## Custom Events

Track non-PII product milestones:

```ts
import { track } from "@weond/analytics";

track("signup_complete");
```

Property values can be text, numbers or booleans. Do not send personal data.

## Turn it on and read the results

```bash
wec settings measurement -p my-app --analytics true --speed true
wec deploy my-app --wait
wec analytics my-app --window 7d
wec analytics vitals -p my-app --range 7d
```

Over MCP, use `weond_get_project_analytics`.

Details: https://developers.weond.com/analytics.md
