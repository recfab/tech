---
created: 2025-06-12T15:51:05
title: "Logging Best Practices: 12 Dos and Don'ts by Better Stack Community"
url: https://betterstack.com/community/guides/logging/logging-best-practices/
tags:
  - SourceNotes
---

- use structured logging
- use "canonical log lines" to summarize the entire request
- use a log aggregator to centralize logs early
	- make sure to set a retention policy because log retention can get expensive if you generate a lot of logs
- logs often contain sensitive data
	- avoid when possible
	- protect them with
		- encryption at rest
		- encryption in transit
		- access controls
	- implement an auto-redaction system to protect against logging whole objects
		- e.g. In Golang, the `log/slog` package provides a 
- don't use logs for everything
	- logs are for what happened
	- metrics are for identifying trends and potential problems
- log to a separate partition than the one your app is running from