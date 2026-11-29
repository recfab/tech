---
created: "2024-07-31T09:21:49-07:00"
day: "[[2024-07-31]]"
---
# Taints (Kubernetes)

- a "taint" on a kube node is a combination of
	- a label
	- its value
	- an effect
- format: `name=value: effect`
	- e.g. `nodetype=pet: NoSchedule`
- tells `sched` that a pod cannot be scheduled on node unless pod has a "toleration" that matches the taint