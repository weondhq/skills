---
name: weond-releases
description: Control how a new version goes live on Weond. Use it for staged production, promoting a build, canary releases in steps, scheduled releases, automatic rollback, deploy hooks for a CMS, preview protection and skew protection.
---

# Releases on Weond

By default a push to the production branch goes live when the build is done. The options below change that. Rollback, previews and deploy hooks work on every plan. Staged, canary and scheduled releases and automatic rollback need Pro or Custom.

## Look first, then go live

```bash
wec settings previews -p my-app --staged true
wec deploy my-app --wait
wec deployments list -p my-app
wec deployments promote <deployment-id>
```

With staged production on, a finished build waits until somebody promotes it.

## Move traffic in steps

```bash
wec canary set -p my-app --enabled true --canary <deployment-id> --weight 10 --steps 25,50,100 --auto-rollback true
wec canary abort -p my-app
```

`abort` sends all traffic back to the live deployment. While traffic is split a backend does not sleep, so its memory is counted the whole time.

## At a set time

```bash
wec releases schedule -p my-app --at 2027-01-15T09:00:00Z
wec releases schedule -p my-app --deployment <deployment-id> --at 2027-01-15T09:00:00Z
wec releases list -p my-app
wec releases cancel <release-id> -p my-app
```

The time can be one minute to 90 days ahead. Without `--deployment`, Weond builds the newest commit at that time.

## Go back

```bash
wec rollback -p my-app
wec releases set-auto-rollback -p my-app --enabled true --percent 10
```

Automatic rollback watches a release for 30 minutes. It goes back when there were at least 50 requests, the share of 5xx errors reaches the limit, and it is at least twice what it was in the hour before. A rollback does not change the Git repository, redirects of the live site, cache rules or variables.

## Previews

Every branch besides production gets its own address, `https://<slug>--<branch>.weond.app`. Static sites have previews on every plan, containers on Custom.

```bash
wec settings previews -p my-app --enabled true --protection members
```

Protection by password or membership needs Pro or Custom.

## Let another system start a build

`wec hooks create cms --branch main -p my-app` prints an address that builds the branch when it is called. It is shown once, so the person saves it in their CMS.

Ask the person before you promote, schedule, start or stop a canary release or roll back. Visitors see each of these.

Details: https://docs.weond.com/release-controls.md
