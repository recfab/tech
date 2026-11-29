# Istio Service Mesh

- Topic: [[kube]]
- injects an [[Envoy Proxy]] sidecar into watched [[kube.kinds.pod]]
	- You can watch an entire namespace by annotating it with `istio-injection=true`
- rewrites networking rules so that all traffic goes through the proxies, without changes to the service
- claim: generally don't need to change the service YAML unless you need special routing.

## Command line tool: `istioctl`

- can generate and apply manifests
- [reference docs](https://istio.io/latest/docs/reference/commands/istioctl/)

## Control plane

- namespace `istio-system`
- components
	- istiod
	- kiali

## Data plane

collective term for all proxies

## Custom Resources

![[istio.crds.*#^preamble]]
## Gotchas

- There is no way to inject sidecars into an already running pod. You need to restart the pods.
- > `NET_ADMIN` and `NET_RAW` capabilities: If pod security policies are enforced in your cluster and unless you use the Istio CNI Plugin, your pods must have the `NET_ADMIN` and `NET_RAW` capabilities allowed.
  > The initialization containers of the Envoy proxies require these capabilities.
  > -- <https://istio.io/latest/docs/ops/deployment/requirements/>
- ## etc
- "Virtual Services"
	- could help us with A/B testing and/or deployments
		- can point to multiple "real" service
			- can help process of splitting up a monolith e.g.
			  by specifying certain sub-paths go to certain services
			- does not have to use kubernetes
			- can set timeout policy
			- can set retry policy
			- defaults to twice
			- can adjust in Virtual Service for each real service
			- can set circuit breaker
			- Failure Injection enables testing the configurations
			- delays
			- aborts