---
tags:
  - Courses
---
by Steve Buchanan
# Getting started with Argo CD

## What is Argo CD?

- review of some stuff I know
	- containers and kuber
	- helm and kustomize
	- docker
	- gitops core concepts
- Argo Project
	- Argo Workflows
	- Argo CD
	- Argo Rollouts
	- Argo Events

## ArgoCD Architecture

- API Server = gRPC / REST server, consumed by Web UI, CLI and CI/CD systems
- Repository Server = maintains the git repos holding the app manifests
- Application Controller = kube controller than monitors running apps and compares live state with desired state

### Components

- `argocd-dex-server` = bundles Dex to delegate auth to external IdP
- `argocd-metrics` = exposes app metrics and API server metrics for Prometheus
- `argocd-redis` = caching for repo server
- `argocd-repo-server`
	- clones git repo
	- generate manifests (e.g. via Helm)
	- caches in redis
- `argocd-server` = the API server

### Supported tooling for generating manifests

- kustomize
- helm
- ksonnet (deprecated)
- Jenkins
- Jsonnet

#### Tool Detection

- JSonnet/KSonnet look for
	- `app.yaml` and `components/params.libsonnet`
	- `*.jsonnet`
- Helm looks for `Chart.yaml` files
- Kustomize looks for 
	- `kuztomize.yaml` (or `.yml`)
	- `Kustomization`

## Installing and Operating Argo CD

### Types of deployments

- Non-HA
	- manifest = `install.yaml`
	- recommended for dev or demo environements
	- single pods / replica for all components
- High Availability
	- manifest = `namespace-install.yaml`
	- recommended for prod
	- tuned for HA and resiliency
	- multiple replicas for supported components
- Core Install
	- manifest = `core-install.yaml`
	- when don't need multi-tenancy features
	- lightweight components
- Cluster level
	- use when have cluster level access and when deploying apps to same cluster that Argo CD is running on
- Namespace level
	- use when namespace level access and deploying to external clusters

### How to install

	- Kubectl
	- Helm

### Argo CD CLI

- access API server
- exclusive features to CLI
	- adding new clusters
	- managing user accounts
	- etc
- scriptable
- common sub-commands
	- `login`
	- `app`
	- `account`
	- `repo`
	- `proj`
	- `version`
	- `proj`
	- `argocd-util`
	- `cluster`
### Web UI 

- supports anonymous access
- Demo env
- Lab env

### Upgrading Argo CD

- follows semver
- kubectl apply

### Setting up RBAC

- Argo CD does not have own user mgt
	- requires SSO or local users (for teams of 5 or smaller)
- 2 roles
	- readonly
	- admin
- Resources
	- clusters
	- projects
	- applications
	- repositories
	- certs
	- accounts
	- gpg keys
- Actions
	- get
	- create
	- update
	- delete
	- sync
	- override
	- action
- Permissions
	- everything except applications
		- syntax `p, <role/user/group>, <resource>, <action>, <object>`
	- applications
		- syntax: `p, <role/user/group>, <resource>, <action>, <appproject>, <object>`
	- stored in a configmap `argocd-rbac-cm`
		- data
			- `policy.default`
			- `policy.csv`
### User management

- by default, only an admin account
- options for other accounts
	- local - small teams or automation
	- sso - larger teams, intergate with external IdP
- local users
	- stored in configmap `argocd-cm`
	- no advanced features (e.g. groups, login history)
	- each user needs to be assigned a builtin role
	- each user needs policy rules or default to `policy.default`
- SSO
	- Dex OIDC when IdP doesn't support OIDC or LDAP
	- existing OIDC provider
		- e.g. Auth0, AD, Google
- Cluster roles stored in a secret

### Argo CD High Availability

- Argo CD is mostly stateless components
- stateful components use etcd database
- redis cache is ephemeral and can be rebuilt
- pre-reqs
	- at least 3 nodes for pod anti-affinity
	- use HA manifest
- multiple replicas

### Backup and Restore

- `argocd admin export` -> yaml file
- `argocd admin import`

### Webhooks

- can be configured to recieve webhooks instead of relying on polling
- supports webhooks from 
	- GitHub
	- GitLab
	- BitBucket
	- Gogs (?)

### Monitoring

- 2 sets of metrics
	- api server metrics
		- request totals
		- response codes
		- etc
	- application metrics
- application monitoring
	- gauge for app health status
	- gauge for app sync status
	- counter for application sync Hx
- notifications
	- Argo CD notifications system
	- Argo kube notifier
	- kube watch

## Deploying and managing apps

- manage clusters
	- default = `in-cluster` = `https://kubernetes.default.svc`
	- must use CLI
	- `argocd cluster add <context-name>`
		- `get`
		- `list`
		- `rm`
		- `rotate-auth`
- projects
	- logical group of apps
	- restrict which repos, clusters, namespaces and types of objects
	- define project roles for app-based RBAC
	- default project allows any repo, cluster and resource kinds
	- can manage in CLI or WebUI
- using repos
	- connect to public or private repos
	- via HTTPS, SSH, GitHub App
- App or apps pattern
	- streamlines creating multiple apps at the same time
- automatic sync
	- apply every object in app
	- polls for differences
- selective sync
	- apply only out-of-sync resources
- sync windows
	- config windows when will sync
	- can be allow or deny
	- can apply to manual or auto sync
	- schedules are in cron format
	- can target apps, namespaces, clusters
- sync phases and waves
	- three phases
		- pre-sync
			- could you use this phase for CRDs?
		- sync
		- post-sync
	- each phase has one or more waves
- rollback
	- auto-sync must be off
	- use history and rollback screen
- deleting an app
	- non-cascade = only the app
	- cascade = the app and its resources
		- this is the typical use case
- app health
	- visible in Web UI
	- pie chart view of apps
- learning resources
	- blog.argoproj.io
	- 📚 "GitOps and Kubernetes: Continuous Deployment with ArgoCD, Jenkins X and Flux"
	- OpenShift GitOps blog
	- GitOps Con
	- 📚 "GitOps Cloud Native Continuous Deployment"