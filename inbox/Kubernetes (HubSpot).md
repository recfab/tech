---
tags:
  - HubSpot
---
# Kubernetes (HubSpot)

- Slack channel: [`#kubernetes`](https://hubspot.slack.com/archives/C428N7CGH)
- [[kube-operators]]
- Some #envvars's are injected by the kubernetes infrastructure at the node-level ([code](https://git.hubteam.com/HubSpotProtected/puppet-deploy/blob/master/modules/hubspot/manifests/k8s/kube_node_utils.pp#L123-L137))
	- `AVAILABILITY_ZONE`
	- `CLOUD_PROVIDER`
	- `DATA_CENTER`
	- `HS_ENV` #envvars
	- `HUBLET`
	- `KUBE_CLUSTER_DOMAIN`
	- `KUBE_CLUSTER_NAME`
	- `NODE_NAME`
	- `REGION`
	- `AWS_DEFAULT_REGION`
	- `AWS_REGION`
	- `AWS_ACCOUNT_ID`
	- `EC2_VPC_ID`
	- `EC2_INSTANCE_ID`