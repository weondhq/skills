---
name: weond-domains
description: Connect custom domains to Weond projects. Use it to add a domain or subdomain, set up DNS with Weond nameservers or manual records, verify it, set a 307 or 308 redirect, or point a domain at a preview branch.
---

# Custom domains on Weond

Weond issues the TLS certificate once the DNS records are right.

## Add a domain

```bash
wec domains add example.com -p my-app
wec domains list -p my-app
wec domains verify <domain-id>
```

A person then sets up DNS in one of two ways.

**Weond nameservers.** Set `ns1.weond.app` and `ns2.weond.app` at the registrar. Weond then creates the records for the site.

**Manual records.** Keep the current DNS provider. `wec domains add` prints the records to set. Add the TXT record, then point the name at the address that belongs to this domain, such as `example.com.cdn.weond.app`, with a CNAME, or with ALIAS for a root domain. Every domain has an address of its own, so never use the one of another domain. `wec domains list` prints the records again while the domain is not connected.

Before you suggest changing nameservers, ask whether the domain receives email or has other DNS records. If it does, use manual records so those keep working.

## Every subdomain, or your own certificate

`*.example.com` sends every subdomain to one project. With the Weond nameservers the certificate is issued for you. With manual records the person uploads a wildcard certificate:

```bash
wec domains add "*.example.com" -p my-app
wec certificates set <domain-id> --certificate @fullchain.pem --private-key @privkey.pem
```

Never print the private key.

## Redirects and branches

```bash
wec domains update <domain-id> --redirect-target www.example.com --redirect-status 308
wec domains update <domain-id> --environment preview --branch staging
```

## If verification stays pending

Remove conflicting `A`, `AAAA` or proxy records, wait until the old TTL has passed, and verify again.

Over MCP, use `weond_manage_domains`. Ask the person before you delete a domain.

Details: https://developers.weond.com/custom-domains.md
