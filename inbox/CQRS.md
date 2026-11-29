---
created: 2025-09-26T16:14:54-07:00
extracted_from: "[[2025-09-26]]"
day: "[[2025-09-26]]"
title: Command Query Responsibility Segregation
---

- separate models for update and display
- "The rationale is that ==for many problems==, particularly in more complicated domains, ==having the same conceptual model for commands and queries leads to a more complex model that does neither well.=="
- recommend only using for part of a system that actually benefits from it due to the overhead it introduces
	- usually easier to share the model
- references
	- [CQRS](https://martinfowler.com/bliki/CQRS.html)
