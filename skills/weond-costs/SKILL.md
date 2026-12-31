---
name: weond-costs
description: Explain why Weond sites are paused, what a Weond workspace costs and what is left this month. Use it when all sites on Weond are paused or a deployment is refused because of a limit, for usage, credit, spending limits, the price of a backend or worker, and choosing a plan.
---

# Plans, usage and credit on Weond

```bash
wec usage
wec billing subscription
wec billing credits
wec billing plans
```

## How it is counted

- A plan has monthly limits. What goes above them is paid from credit that was added in advance, so there is no bill at the end of the month.
- If traffic or backend usage is over the plan and no credit is left, **every site in the workspace pauses** until credit is added or the limits reset. If only build minutes run out, sites stay online and new builds wait.

| Above the plan | Price |
| --- | --- |
| Edge requests | $0.40 per million, each started million in full |
| Bandwidth and outgoing traffic of backends | $0.08 per GB |
| Build minutes | $0.01 per minute |
| Storage | $0.15 per GB a month |
| Backend memory | $0.013 per GiB-hour, only while requests are served |
| Backend CPU | $0.10 per vCPU-hour, while active |

`wec billing plans` prints the current plans and rates. Run it before you name a price, because this table can be older.

## Estimates

- A web backend has 2 GiB. 100 hours of serving a month are 200 GiB-hours. Pro includes 250.
- A background worker runs all the time, about 1,460 GiB-hours a month. On Pro that takes about $16 of credit.
- A static site costs nothing for memory or CPU.

## Sites are paused

1. `wec usage` shows which limit was reached.
2. Say what the choices are: add credit, a higher plan, or wait for the reset.
3. Look for the cause, such as a worker that nobody needs, crawlers (`wec analytics bots`), or large files without a cache rule.

## Money is the person's decision

`wec billing add-credit --cents 2500`, `wec billing upgrade <plan>` and `wec billing portal` print a link that the person opens and pays. `wec billing spending-limit --enabled true --limit-cents 2000` caps what extra usage may spend in a month. Never run one of these without a clear yes to that amount.
