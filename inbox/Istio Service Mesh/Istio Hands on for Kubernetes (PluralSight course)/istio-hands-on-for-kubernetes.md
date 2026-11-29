# Istio Hands on for Kubernetes

:type: [[course]]
:url: <https://wizards.udemy.com/course/istio-hands-on-for-kubernetes/>
:last-updated: 7/2021
:creators: Richard Chesterwood, Prageeth Warnak

> Istio lifts kuberentes to new levels

## Section 1: Introduction

- Canary releases
- resilience with circuit breakers
- improve security by setting encryption throughout the cluster

## Section 2: Getting Started

- [[Istio Service Mesh]] is a collection of tools and frameworks packaged together
- Is a [[service-mesh]]
  - relatively new concept (or at least popularity)
  - kube on it's own is not quite enough
  - not just relevant to kube
    - any distributed architecture benefits from a service mesh
    - kube is most common
  - several pods, with 1 or more containers, networked together
  - use service discovery in kube to make calls between pods
  - problem with bare kube deployment
    - good at managing the pods, scheduler will take pod out of service
    - not good at managing interconnections between the pods
    - microservice arch, with more services => more difficult to track down faults
  - setup so that all network traffic in cluster routed through service mesh software
    - source container doesn't call target container directly
    - mesh logic
      - before sending off to target container
      - after returning from target container
      - or both
    - big features that everyone is looking for from a service mesh
      - Telemetry
        - metrics about indiv network requests
      - Tracing
        - chains of calls
      - Traffic Management
        - reroute requests based on condition
- How Istio implements service mesh
  - injects a proxy container into pods
  - DNS trickery => container thinks it calling the target but actually calling the proxy
- `istio-system` namespace = "Control plane"
  - arch much more complicated pre-1.5, when internals were refactored
    - "Pilot"
    - "Citadel"
    - etc.
  - now mostly 1 pod: `istiod` (Istio Daemon, prev called "Pilot")
  - other pods may be e.g. Kiali
  - there are ~6 pods in control plane
- Data Plane = collective term for all proxies
- Claim: We shouldn't have to make changes to our containers
	- turn mesh on or off
	- exception: Tracing

## Section 3: Hands on Demo

- `istioctl` can generate YAML, and optionally apply them
- course downloads have default set of manifests for istio
	- no need to download istioctl right now
- CRDs
	- `VirtualService`
- course downloads `warmup-exercise/1.yaml` and `2.yaml` create these pods in istio-system
	- `grafana`
	- `istio-egressgateway` 
	- `istio-ingressgateway`
	- `istiod`
	- `jaeger`
	- `kiali`
	- `prometheus`
- warmup `3-kiali-secret.yaml`
	- username
	- passphrase
- warmup `4-application-fullstack` has an example app to showcase Istio
- enable sidecar injection
	- can modify app yaml
	- or auto-inject sidecar
		- not enabled by default
			- give namespace a specific label `istio-injection=enabled`
- init container
	- runs before main container
	- istio uses this for setup
- example app: Fleet Manager
	- bug: truck geoloc data supposed to update every ~5s but it's not and showing trucks moving <5mph
	- cause: some kind of bottleneck?
- kiali will tell you (from docs)
	- which microservices are in the mesh
	- how they are connected
	- how they are performing
- CRD `ServiceEntry` (shows as a left-facing, squared pentagon, kind of like 🏷️)
	- for connections to other systems
- aside: had to beef up the cluster so nodes have more RAM and 2 VCPUs (hopefully that's enough)
- within kiali, graph views will show connections
	- some arrows will be red if there are a lot of errors for that connection
	- in example, troublesome connx between staff-service (internal) and driver-monitoring (external)
	- Recommendation: Circuit Breakers
		- common rec for microservices
	- perhaps fleetman-driver-monitoring is optional, nice to have but not crit
		- => take it out of service to improve perf of whole system
- with microservices, any indiv service failing should not take down the rest of the system
	- although, will be degraded
- calls to external services still go through proxy
- add a time out
	- fleetman-driver-monitoring is a `VirtualService`
		- has `spec.hosts[]` field
		- and routing info
		- often used to represent legacy systems
		- Q. Could you use it for databases?
		- field `spec.http.timeout`

## Section 4: Introducing Envoy

- proxy used by Istio
- open source, orig written by Lyft
- envoyproxy.io
- not written with kube in mind
	- it's just one environment it can work in
- envoy = low level
	- needs other stuff around it to be useful

> [!warning]
> Enjoy has a term "cluster".
> This is not a kube cluster.

- `VirtualService` turns into Envoy configuration under the hood
- probably will not need to understand guts of enjoy for a long time
	- knowing the higher level istio components is usually enough
- written in C++
- proxies enable
	- policies
	- telemetry
	- traffic management
		- canary
		- A/B tests
		- Blue/Green deployments
		- deploy test software into prod
- hello world example
	- prefix based
		- starts with `/google` -> Google
		- starts with `/vpp` -> VirtualPairProgrammers.com
	- multiple real websites behind proxy
	- this is a reverse proxy setup
	- i.e. client knows it's hitting a proxy
	- in a regular proxy, it's transparent
- "prebuilt binaries" are docker images
	- if want native binary, have to build it yourself
- minikube docker-env
	- use eval to setup env variables
- config file is a rather large yaml file
- admin endpoint
- standard endpoint
- `Cluster` (envoy concept)
	- a collection of targets
	- e.g. mult backend containers -> can load balance
- `/etc/envoy.yaml`
- images and css likely won't work without response rewriting

## Section 5: Telemetry

- don't need special annotations for simple setups, other than `istio-injection=enabled` on the namespace
	- if need special routing => minor changes to resources
- there is no way to inject a side care to already running pod => need to restart the pods
- `kubectl delete po --all` = bouncing the pods
- wht do you need installed to get benefits of Istio and telemetry?
	- side cars running in all pods we want to monitor
	- control plane up and running
		- => don't _need_ any istio specific yaml
- service graph
	- how connected, based on traffic
		- if a line is gray, no traffic in timeframe
		- eventually line will be removed from graph entirely
	- double-click on a node to drill down
- workload graph
	- Deployments (or just pods?)
	- edge-labels option: response time
	- double-click on a node to drill down
- kiali dynamic traffic routing
	- make dynamic changes to application **live**
	- useful in **emergency** situations
- CRDs for traffic management
	- `VirtualService`
	- `DestinationRule`
- kiali actions on VSs
	- create weighted routing
	- create matching routing
	- suspend traffic
	- shows a branching icon (looks kind of like the git icon) if traffic rules are applied
- when to tweak in kiali vs yaml and git
	- emergency
	- experimenting in low impact env
- kiali = high level, jaeger = details
- dist tracing is built into to Istio, at Proxy level
	- caveat: need to propagate headers
	- get additional spans that may not have expected due to the proxy
- histogram will make outliers visible
- there is a page "What's required for dist tracing" in the istio docs
	- Istio has not way to correlate inbound and outbound requests (which is why have to propagate headers)
- Grafana 101
	- different metrics in diff contacts
	- istio cares about low-level metrics
	- istio workload graph
	- istio perf dashboard
	- istio mesh dashboard

## Section 6: Traffic Management

- canary releases
	- when risky, mitigate risk by making new version only "live" a certain % of the time
	- especially valuable on large sites (e.g. > 1 million users)
	- limit liability and number of support tickets
	- aka staged releases
- hacky canary release in vanilla k8s
	- this is a kludge

![[istio-hands-on-for-kubernetes 2023-02-21 15.01.59.excalidraw]]
 - there is a defacto standard in kube to use the `app` label
 - version grouping
	 - version app graph - separate versions
	 - app graph groups - versions together
	 - kiali relies on labels `app` and `version`
		 - istio can use any labels
 - create weighted routing
	 - this creates a virtual service and dest rule
	 - will add label `kiali_wizard=weighted_routing`
	 - weights must sum to 100
 - what is a `VirtualService`
	 - enables routing rules in Service Mesh
		 - how diff from Service
		 - where fit into arch?
- Kube Service
	- find corresponding pod to direct traffic to
	- inter-service calls are pod-to-pod
	- DNS lookups
		- Service configures internal DNS
- VirtualService configures the proxy
	- Envoy does the work. Istio configures Envoy
- Svc and Vsvc aren't really related
- VSvcs are namespaced
	- typically same ns as underlying service
- istio recommends using fully qualified service name in `host` field
- `subset` field refers to subset name from corresponding DR
- `DestinationRule`
	- defines which pods should be part of each subset
	- `labels` field is a selector
		- i.e. find pods with those labels
- kube api will not complain if VS has invalid host
	- it only checks when subset is invoked (i.e. at runtime)

## Section 7: Load Balancing

- session affinity
- DR `trafficPolicy` field
	- `trafficPolicy.loadBalancer.consistentHash` 
		- can hash a user cookie
		- a header
		- or ip address

> [!warning]
> weighted routing and session affinity do not work well together
> - order of operations problem
> 	- weighted routing applies first, then load balancing applies
> 	- traffic policy is really for delegating pods within a subset
> 		- not delegating among subsets
> 	- there is an issue on GitHub re: Envoy support for this (#8167 on Envoy project)

- Do not have to specify weight on VS when there is only one dest
- what is consistent hashing for
	- deployments or replica sets
	- same instance of pod
	- perf enhancements
		- caching some computations based on the user and want to route to same pod to take advantage of cached value
	- ==Do not rely on this to implement sessions==
		- never rely on a particular pod existing

## Section 8: Gateways

- docs don't really explain why to use one
- alternative to Ingress
- ==recommendation==
	- if working on routing for front-end apps, use curl to test to avoid caching issues with browser or front-end framework
- front-end api calls will bypass the proxy
	- => VirtualService routing won't work
	- solution: Edge Proxy
		- `Gateway` configures the edge proxy
- Ingress Gateway is a regular pod
	- corresponding service type = `LoadBalancer`
	- typically there is 1 config for entire system
	- `spec.hosts.*` - restrict to specific domains
- Prefix routing
	- `spec.http` on VS

```yaml
spec:
  http:
  - match:
    - uri:
      - prefix: '/experimental'
    - uri:
      - prefix: '/canary'
    route:
    - destination:
        host: 'fleetman-app'
        subset: 'experimental'
  - match:
      - uri:
        - prefix: '/'
    route:
    - destination:
        host: 'fleetman-app'
        subset: 'original'
```

- can also match on 
	- method (GET or POST)
	- regex
	- headers
	- etc (full list in docs)
- subdomain routing
	- has fewer gotchas
	- can modify `/etc/hosts` if don't have a domain to use
	- Gateway
		- hosts
			- `"*.fleetman.com"`
	- corresponding Vsvc
		- hosts
			- "expirimental.fleetman.com"
- apply istio features to traffic entering cluster
	- e.g. monitoring, routing rules
- w/o poentially breaking routing rules
	- e.g. 90/10 canary
- edge proxy
	- there is a container `ingress-gateway`

## Section 9: Dark Releases

- release software without testing it
- `http.match.headers`
	- keys are case-sensitive header names
		- (I don't think headers are supposed to be case sensitive)
- can give name to routing rules
- final route w/o match clause is a catch-all
- header-routing
	- test with curl or "Mod Header" browser add-on
- canary = random, without user having to do anything
- problems with staging environments
	- full duplicate of all infra
	- can't always be exact
		- e.g. Billing - don't want to charge real users in STAGE
- production release = switch routing
	- more likely to keep working
- Dark releases
	- killer feature of istio
	- all microservices must propagate headers

## Section 10: Fault Injection

- Configure Envoy to fail n% of the time
- kiali action : suspend traffic
	- still creates a DR
- can also inject delays
	- will highlight errors or bad UX
- is a form of Chaos Engineering

## Section 11: Circuit Breaking

- cascading failures
	- unpredictable
	- hard to debug
	- industry solution = circuit breaking
		- e.g. Hystrix (Java lib from Netflix)
- "fail fast"
- Martin Fowler has an article on it
- problem: classic circuit breaking is in code
	- every microservice has to implement
	- envoy can do this for us
- logic: if N failures from $pod, for interval M, will stop LB for, say, 5 mins
- `outlierDetection` in DR
- vsvc = custom routing
- DR = config load balancer
- canary needs both but are _not always_ in a pair
- can config mult. circuit breakers at a fime
- DR `spec.trafficPolicy.outlierDetection` 
	- `interval` (default 10s)
	- `consecutiveGatewayErrors`
	- `consecutive5xxErrors`
		- 502, 503, 504
	- `baseEjectionTime`
		- mult by num times ejected
			- e.g. 30s x 1 = 30s, x2 = 60s, x3 = 90s
	- `maxEjectionPercent`
- `fortio` = load test lib for golang
- Circuit breaking not enabled by default
	- need to set at least one field

## Section 12: Mutual TLS

- big win, nearly trivial
	- just a few lines of YAML
- anytime have more than 1 node, mTLS is helpful
- TLS combats man-in-the-middle attack
- Q. Do you care that intra-pod / in-cluster traffic is unencrypted?
	- A. You should
- mTLS in vanilla kube is very difficult
- from "Fallacies of Distributed Computing"
	- "The network is homogenous"
- no way to know whether cluster is entirely within one datacenter
- multi-az cluster => definitely leaving the building
- also, Cloud Provider can sniff traffic
- advice: even if on a single node, do not assume traffic will stay in the building
- the envoy proxy is a sidecar
	- kube will always schedule all containers in a pod on the same node
	- => it's okay that `<app container> -> <sidecar>` traffic is unencrypted because it definitely won't leave the building
- istiod has a component ("Citadel") to manage certs
- mutual part of mTLS means
	- calling proxy verifies ident of callee
	- vice versa
- enforce policy to upgrade all proxy-to-proxy traffic to use https
- already enabled by default in newer versions of istio
- `STRICT` vs `PERMISSIVE` mTLS
	- Permissive
		- NS not setup for istio
		- pod won't have proxy
		- cannot be upgraded
		- call will succeed but will be insecure
- port used by Istio = `32,000`
- ![[istio-hands-on-for-kubernetes 2023-02-21 17.27.02.excalidraw]]
- `STRICT` rejects any non-istio-enabled pods
	- CRD `PeerAuthentication`
		- in `istio-system` NS
		- `spec.mtls.mode=STRICT`
		- applies to whole system

## Section 13: Customizing and installing Istio with `istioctl`

- `$ istioctl install` = basic installation
- `$ istioctl uninstall` is an experimental feature
- profiles = named configurations
- there are 2 of note
	- "default" - basic, prod setup
	- "demo" - dem envs on systems with modest resources
		- also enables high levels of tracing and access logging
		- and egress-gateway
	- really just for tuning
- addons / integrations
	- UI components
		- kiali
		- grafana
	- prometheus
	- cert manager
	- jaeger
- tuning profiles
	- predefined tunings are pretty good
	- profiles
		- default
		- demo
		- minimal - control plane only
		- remote - multi-cluster service mesh
		- empty - nothing. can be used as a base profile
		- preview - has experimental features
- istio profile dump demo
	- demo profile enables egress-gateway
		- disabled by default as prod clusters typically don't need it
- profiles are IstioOperator CR
	- can be used by Istioctl even if the CRD is not installed on the server
	- `istioctl install -f tuned-profile.yaml`
- auth: uses third party tokens
	- can drop down to first party if third party not supported by cloud provider
- cpu and memory
	- `Operator...ingressGateways[].k8s` = standard kube settings
- `istiod` used to be called `pilot`
- istiod default requests
	- cpu: 500m
	- mem: 2Gi
- proxy default requests
	- CPU: 100m
	- mem: 128Mi
	- => \$\$\$ to run
- generating yaml manifests
	- run IstioOperator through processor
	- `istioctl manifest generate -f operator.yaml`
	- result YAML approx = 6000 LOC
	- drawbacks
		- does not include istio-system NS
		- there are CRDs in the YAML that don't get applied in correct order
			- => separate the CRDS

## Section 14: Upgrading Istio

- awkward and risky because istio is infrastructure and cuts across entire arch
- 2 procedures recommended by istio
	- canary
	- in-place - easy, but risky (downtime)
- in-place only supports 1 minor version step at a time
- if upgrading istio, don't necessarily need to upgrade addons
- in-place = `istioctl upgrade`
- ingress-gateway is just as critical as control plane
	- since it's how all traffic gets into the cluster
- reminder: istio has not way to change sidecars on running pods
	- => need to bounce pods after Istio Upgrade
- "canary upgrade" (rolling upgrades)
	- this is the approach recommended by the Istio team
	- why is in-place so risky?
		- tries to avoid downtime, so brings up new istiod, which proxies detect and connect to => connected to 2 istiod for a short time
	- proxies are not upgraded at the same time as control plane, until pod restart
	- canary is a misnomer; "staged" or "rolling" are better
	- istioctl install takes `revision` as an arg, and will use value in pod name
		- e.g. revision=1-7 => pod name = `istiod-1-7-xxxxxx`
		- label `istio.io/rev`
	- `istioctl proxy-status` on namespace
		- shows all proxies
		- which istiod & version
- update the rev in the namespace YAML, then rolling pod restart
- finally, uninstall prev revision of control plane
- Third option: live cluster switchover
	- requires strict control over cluster and app arch
	- all pods stateless
		- external storage
	- regeneratable from source control
	- provision new cluster with new istiod
	- update DNS entries
	- traffic does to both clusters
	- when old cluster is drained, can delete it
- istio is complex, but powerful
	- power comes at a cost
