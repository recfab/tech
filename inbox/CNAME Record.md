---
created: 2025-10-22T17:12:08-07:00
up: "[[DNS]]"
aliases:
  - '"Canonical Name" Record'
---

- alias a domain to another domain
	- e.g. `CNAME foo.com bar.com`
		- foo.com is the alias
		- bar.com is the canonical name
- spec: cannot create CNAME record at the apex of the zone
	- meaning `CNAME bar.com foo.bar.com` is illegal
	- instead, create an [[A Record]] record that points to another `A` record