---
shortnames: sts
tags:
  - Kubernetes/Kinds
---
# StatefulSet

- Designed for stateful applications, and maintain a sticky identity for each of the pods
- Ideal for applications that need 
	- stable network identifiers, persistent storage, 
	- ordered deployment
	- ordered automated rolling updates.
- Naming scheme for pods: `<sts name>-<n>` e.g. with an sts named `example` with 3 replicas, the pods would be named
	- `example-0`
	- `example-1`
	- `example-2`