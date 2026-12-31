---
description: Connect a domain to a Weond project and help with the DNS records
argument-hint: "<domain> [project]"
---

Connect a domain with the `weond-domains` skill. Arguments: $ARGUMENTS

1. Use the project from the arguments or the linked folder. Without a domain, show `wec domains list -p <project>` and ask what to do.
2. Ask whether the domain receives email or has other records. If it does, keep its DNS provider and set the records by hand, so nothing else breaks.
3. Run `wec domains add <domain> -p <project>` and show the records in a table: type, name, value.
4. The person sets them at their DNS provider. Then run `wec domains verify <domain-id>`.
5. If it stays pending, ask the person which records their DNS provider shows now, compare them with the ones that are needed, and name the difference.
