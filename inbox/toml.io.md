---
created: 2026-05-21T17:47:39-07:00
url: https://toml.io/en/
title: "TOML: Tom's Obvious Minimal Language"
---
# TOML: Tom's Obvious Minimal Language

- maps to hash table
- easy to parse

## Example document from the homepage

```toml
# This is a TOML document

title = "TOML Example"

[owner]
name = "Tom Preston-Werner"
dob = 1979-05-27T07:32:00-08:00

[database]
enabled = true
ports = [ 8000, 8001, 8002 ]
data = [ ["delta", "phi"], [3.14] ]
temp_targets = { cpu = 79.5, case = 72.0 }

[servers]

[servers.alpha]
ip = "10.0.0.1"
role = "frontend"

[servers.beta]
ip = "10.0.0.2"
role = "backend"
```