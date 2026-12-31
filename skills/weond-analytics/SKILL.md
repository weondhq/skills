---
name: weond-analytics
description: Read and explain the visits, events, funnels and Core Web Vitals (LCP, INP, CLS, FCP, TTFB) of a project on Weond, and turn measuring on or off.
---

# Web analytics and loading speed on Weond

## Read the numbers

```bash
wec analytics my-app --window 7d
wec analytics vitals -p my-app --range 7d
wec analytics live -p my-app
wec analytics bots -p my-app --range 7d
wec analytics funnel -p my-app --steps '[{"type": "pageview", "value": "/pricing"}, {"type": "pageview", "value": "/signup"}]' --range 7d
```

- Requests, bandwidth, latency and errors are there for every project. Visits and loading speed need measuring in the pages, see below.
- LCP, INP, CLS, FCP and TTFB are values at the 75th percentile: three of four visits were at least this good.

| Value | Good | Poor |
| --- | --- | --- |
| LCP | up to 2.5 s | above 4 s |
| INP | up to 200 ms | above 500 ms |
| CLS | up to 0.1 | above 0.25 |

- Few visits make the values jump. Say how many there were before you draw a conclusion.
- Compare the same number of days, and look at weekdays and weekends apart.

## Turn measuring on

```bash
wec settings measurement -p my-app --analytics true --speed true
```

The pages also have to load the measuring script. The analytics setup page of the project in the dashboard shows the person how to add it to their framework. It takes effect with the next deployment.

## Privacy

No cookies are used. A visitor is a random id in the browser that belongs to one project and changes after 90 days. Events must not contain personal data, such as names or email addresses. In many countries the operator of the site has to tell visitors about the measuring or ask for their consent, so mention that when you turn it on.
