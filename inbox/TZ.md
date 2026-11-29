---
created: 2025-05-27T15:18:59-07:00
docs-url: https://www.gnu.org/software/libc/manual/html_node/TZ-Variable.html
tags:
  - envvars
---
Indicates the Timezone of the current system

## Caveat about `Etc/GMT*` identifiers

- In general, a positive offset indicates "East of Greenwich", and a negative one means "West of Greenwhich".
	- POSIX happened to have made the opposite decision, so for compatibility with these identifiers, the operand should be flipped when mapping between POSIX and UTC.
- Historically, these identifiers had more usage, but now that the timezone database covers most nearly all the world, the main use is by ships at sea.

## References

- [Time zones `Etc/GMT`, why it is other way round? (Stack Overflow)](https://stackoverflow.com/questions/53076575/time-zones-etc-gmt-why-it-is-other-way-round)
- [TZ Variable (The GNU C Library)](https://www.gnu.org/software/libc/manual/html_node/TZ-Variable.html)
- [tz database - Wikipedia](https://en.wikipedia.org/wiki/Tz_database#Area)
