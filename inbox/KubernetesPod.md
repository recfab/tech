---
created: 2024-07-31T09:30:07-07:00
up: "[[kube]]"
title: Pod (Kubernetes)
aliases:
  - kube-pod
tags:
  - Kubernetes/Kinds
---
# Pod

- Abstraction over one or more containers
- One container for primary workload of the pod
	- zero or more containers, called "sidecars"
		- may provide additional functionality
		- usually more cross-cutting concerns, e.g. observability