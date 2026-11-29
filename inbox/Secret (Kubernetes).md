---
created: 2025-11-04T13:13:26-08:00
day: "[[2025-11-04]]"
aliases:
  - Secret
up: "[[kube-kinds]]"
---

- like [[ConfigMap]]s, secrets can be bound to environment variables or mounted as volumes
- the data in a secret is not actually encrypted, but base64 encoded
- instead, protect with RBAC
- There are operators that allow for real encryption so that e.g. you can store them in source control
	- however, these usually work by creating Secrets automatically 
