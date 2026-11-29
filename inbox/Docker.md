---
tags: []
---
# Docker

- Use `RUN --mount=type=cache` to cache directories for compilers and package managers
- Dockerfiles only support one `CMD` instruction. 
	- From the [docs](https://docs.docker.com/engine/reference/builder/#cmd):
	  > There can only be one CMD instruction in a Dockerfile. If you list more than one CMD then only the last CMD will take effect.
## References

- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
	- [&sect; RUN --mount=type=cache](https://docs.docker.com/engine/reference/builder/#run---mounttypecache)
