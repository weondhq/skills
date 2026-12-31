---
name: weond-teams
description: Manage people and workspaces on Weond. Use it to invite members, choose roles, switch workspace, move a project to another workspace, review access and read the audit log.
---

# Teams and workspaces on Weond

```bash
wec workspaces list
wec workspaces use my-team
wec members list
wec members invitations
```

## Roles

| Role | Can do |
| --- | --- |
| Viewer | See projects, deployments, domains and usage |
| Developer | Also create projects, deploy, roll back, manage cron jobs and domains |
| Admin | Also manage variables, build settings, members and billing, and delete projects |
| Owner | Also transfer or delete the workspace |

Give the lowest role that is enough. Somebody who only deploys is a developer, not an admin.

```bash
wec members invite ada@example.com --role developer
wec members role <user-id> admin
wec members remove <user-id>
```

Free and Vibe have one seat, Pro has ten, Custom more. Before you invite, change a role or remove somebody, repeat the name and the role and wait for a yes.

## Move a project

```bash
wec projects transfer --project my-app --to other-team
```

Deployments, domains, variables, cron jobs and analytics go with it, and the site stays online. Connections to services and Live Config, shared variable groups, alerts and log drains stay behind, so list them first and set them up again. The person has to be owner or admin in both workspaces, and the new one needs the same plan or a higher one.

## Review access

1. `wec members list`: does everybody still need this role?
2. `wec tokens list`: are there tokens that nobody uses?
3. `wec security policy` shows whether two factor authentication is required, on Custom also `wec security audit-log --limit 50`.

Report what you found and let the person decide. Single sign-on, SCIM and address allowlists belong to Custom: https://docs.weond.com/enterprise-security.md

Details: https://docs.weond.com/teams-security.md
