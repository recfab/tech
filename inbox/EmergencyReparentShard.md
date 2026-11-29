---
tags: []
up: "[[vtctldclient]]"
---
# vtctldclient EmergencyReparentShard

- ERS is generally a safe operation as long as
	- semi-sync is active
	- there are at least 2 other replicas to choose from
- Try [[PlannedReparentShard]] first
	- at least sometimes?
	- I'm still not totally clear on the differences
- handler setup in code: https://git.hubteam.com/HubSpot/vitess-upstream/blob/18fbe37346e2e4c797334ae96302b61eff522c08/go/vt/proto/vtctlservice/vtctlservice_grpc.pb.go#L3189
- actual implementation: https://git.hubteam.com/HubSpot/vitess-upstream/blob/af200130cf6d36f31f486dc6e1452b27f96d2a5b/go/vt/vtctl/grpcvtctldserver/server.go#L932