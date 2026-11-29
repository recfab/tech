---
tags:
  - WotC
  - Meetings
---
# 11:00 Istio Kiali Sync
attendees:: [[MarcialWhite]], [[Ernie Nelson]]
### Agenda
- Lets sync up on the istio+kiali work. I seek to verify this is the intended direction, and that no additional work is needed for the card
- Demo app (2048): <http://istio-gw.istio-prototype.wotctt.com>
- To hit the kiali dashboard, auth to tt-devops-istio-prototype cluster, then `istioctl dashboard kiali` and follow the link
- MR is merged: https://gitlab.com/wotc/platform-infrastructure/infrastructure/-/merge_requests/32

### Minutes
- some weaknesses/callouts to highlight:
	- protocol detection, "server-speaks-first", hostNetwork
	- all apps must be labelled "app:" and "version:"
	- gateway/ingress/virtualserver alignment over namespaces is weird
	- what is the desired routing topology? I've really liked "single NLB to ingress routes w/ traefik" -- but I see many ELB's in wotc-tabletop-dev, etc
	- the kiali config is a bit hacky and likely hard to maintain
	- no certificate/ca management, current default ca of 10 years .... good enough? we'll need more effective cert management and distribution (a la cert-manager+trust) in order to effectively implement mTLS if thats interesting
	- didn't expose argocd because the latest release patched a critical authentication bug ... there is no reason [[ArgoCD]] should be allowed to play auth on a public network