---
created: 2025-01-09T18:25:29-08:00
title: kebab-case
aliases: 
tags:
  - "#NamingConventions"
---
# `kebab-case`

- lowercase alphanums and hyphens only
- looks kind of like a kebab skewer, especially when `there-are-several-words`

## Common uses

- URLs
	- Required for domains. 
	- often used for the path component also, but that's not a strict requirement
- Kubernetes resource names and labels
	- These are actually based explicitly on the DNS rules. See [Object Names and IDs | Kubernetes](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#dns-label-names)
- pretty sure they are used as identifiers in LISPs, but i have no hands on experience
- CSS property names

## Pros and cons

- [p] I just think it's neat
	- I like that you can type it without the shift key, meaning you only need one finger making it less stressful on your hands
- [p] Feels natural in a web context
- [p] Feels natural in a terminal context
- [c] Not [[double-click-to-select]] friendly
