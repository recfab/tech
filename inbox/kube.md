---
created: 2025-07-03T09:40:05-07:00
day: "[[2025-07-03]]"
title: Kubernetes
---
# Kubernetes

- [[kube-prometheus-stack]] has so many components, that `last-applied-configuration` annotation gets so long that the kube api will reject it
	- separate out the CRDs into their own [[ArgoCD]] App
	- vanilla install of Argo CD & kube-prometheus-stack
		- do we need any of the fancy features?
- [[kube.kube-metrics-server]] provides api level access to C-Advisor metrics


KUBE_CONFIG_PATH

# Kubernetes


- docs on hooks: https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/
- blog post about finalizers https://kubernetes.io/blog/2021/05/14/using-finalizers-to-control-deletion/


- [[2022-05-25 1100 Istio Kiali Sync]]
- **[[Istio Service Mesh]]**
- **[[Kubernetes Fundamentals (acloud.guru course)]]**

# Kubernetes


- docs on hooks: https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/
- blog post about finalizers https://kubernetes.io/blog/2021/05/14/using-finalizers-to-control-deletion/

## Kinds

- [[StatefulSet]]
- [[kube-daemonset]]
- [[kube-deployment]]
- [[ReplicaSet]]
- [[KubernetesPod|Pod (Kubernetes)]]
- [[kube-service|Service (Kubernetes)]]

## Ecosystem of tools

- kubie
- stern
- kubectx
- kubens

## Misc

### Get pod logs

```sh
$ kubectl logs <pod-name>
```