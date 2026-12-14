---
name: weond-domains
description: Attach custom domains, verify nameservers (ns1.weond.app and ns2.weond.app), configure automatic TLS 1.3 certificates, and set 307/308 redirects on Weond.
---

# Weond Custom Domains

Use this skill when connecting a custom domain or subdomain to a Weond project.

## Recommended Method: Weond Nameservers

Point the domain at your registrar to:

- `ns1.weond.app`
- `ns2.weond.app`

Once delegated, Weond verifies ownership directly against authoritative TLD and public DNS resolvers, creates edge routing records automatically, and provisions TLS 1.3 certificates. Apex and `www` share one domain slot.

## External DNS / Email Preservation

If the domain hosts email (`MX` records) or custom DNS records elsewhere, keep your existing nameservers and use the manual DNS verification flow (add the `_weond.<domain>` `TXT` record and point `CNAME` / ALIAS to `edge.weond.app`).

## CLI & MCP Commands

```bash
weonc domains add example.com -p my-app
weonc domains list -p my-app
weonc domains verify <domain-id>
weonc domains update <domain-id> --redirect-target www.example.com --redirect-status 308
```

Or use the `weond_manage_domains` MCP tool with `action: "add" | "verify" | "update" | "delete" | "list"`.
