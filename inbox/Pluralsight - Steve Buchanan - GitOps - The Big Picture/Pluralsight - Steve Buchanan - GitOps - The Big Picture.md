# [[GitOps]]: the Big Picture

by Steve Buchanan

- Framework for IaC / CICD
- Tools

## Understanding what GitOps is

> [!info] Definition
> GitOps is an operating model pattern for Cloud Native applications and Kubernetes, storing application & declarative infrastructure as code in git as the source of truth used for automated continuous delivery

- The above definition was presented as a quote in the original slide, but without a citation
	- I presume it is the author's definition
- allows to push code, not containers
- git = source of truth for desired state of entire system
- if it can be described, it can be automated (not just ArgoCD and similar tools)
	- apps
	- dashboards
	- config
	- monitoring
- not limited to [[kube]]
- term coined by [[AlexisRichardson]] of Weaveworks in blog "Operations by Pull Request"

## Understanding the need for GitOps

- Use cases
	- Cloud native deploy
	- Service rollouts
	- Infra
- common anti-patterns
	- dev throws over the wall to ops
	- app code and infra code are disconnedted from prod
	- ops code may not be tracked in source ctrl
		- poor auditability: who did what, when?
		- silod

![[Steve Buchanan - GitOps - The Big Picture 2023-02-21 11.44.29.excalidraw]]

### Benefits

- enhanced DX
	- use tools already know
- continuous sync
- audit trail
- simplified ops
- continuous security

### DevOps vs GitOps

- (this section seems poorly informed / explained)
- DevOps
	- push model
	- app and deploy pipelines are separate
- GitOps
	- pull model
	- replaces scripts of kubectl, TF and Helm with operator

### GitOps vs Iac

- syncs state of live environment with IaC
- principles
	- git = source of truth for entire system
		- desired state
		- declarative
	- autonomous agents ("operators")
		- enforce desired state
		- alert on drift
		- auto-delivery of approved changes
- practices
	- favor pull over push
	- 2 repos per app (so many repos!)
		- source code
		- config core
	- secret management
	- backup management

## Understanding GitOps Architecture and Tooling

- kubernetes as the orchestrator
- docker as the container runtime
- Container / helm registry
- Flagger
- ArgoCD
- GitOps operators
	- Flux
	- ArgoCD
	- Kube Stack (infra framework)
	- Jenkins X (jenkins-x.io)
- CNCF = Cloud Native Computing Foundation
- CDF = Continuous Delivery Foundation
- CNCD Technology Radar
	- an opinionated guide
	- https://radar.cncf.io/overview
- Arch
	- source control
	- container / helm registry
	- operator (core of GitOps)
	- runtime environment
	- namespace layout
	- secret storage
- Decision points
	- how many clusters
	- namespace layout
	- which operator
- Types of operators
	- cloud infra
		- infra automation
	- cluster
		- application automation
- Kubestack
	- framework for infra automation
	- uses Terraform and Kustomize
	- all changes start with Git commit
	- https://kubestack.com/framework/documentation/gitops-process
- Resources
	- https://weave.works/technologies/gitops
	- https://manning.com/books/gitops-and-kubernetes
	- https://leanpub.com/gitops
	- https://github.com/gitops-working-group

## GitOps selling points

- single source of truth ensures state in declarative way
- changes go through pull requests, approvals before deployment
- rollback strategy becomes easier with ability to revert a commit / PR
- deployment, updates, deletes all made the same way: through GitOps automation
- CD no longer has unrestricted access to cluster / infra
	- user access determined by git repo access on cluster via operator
- no more manual changes to cluster
	- changes are specified in manifests hosted in git and enacted via operator
