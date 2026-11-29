---
created: 2026-01-16T14:22:26-08:00
date: 2026-01-16
title: Claude Code
web: https://claude.com/product/claude-code
---
# Claude Code

- the CLI installs to `~/.local/bin/claude` 
- there are also IDE plugins
- https://github.com/travisvn/awesome-claude-skills
- https://platform.claude.com/docs/en/home

## useful commands

- `/mcp` configure MCP servers
- `/plugins` search, install and manage plugins
- `/terminal-setup` configures terminal integrations, including `Shift+Enter` for newlines

## `~/.claude` directory

- `~/.claude/commands/*.md` - repo level custom slash commands
	- everything must fit in one file
	- simpler but more limited than skills
- `~/.claude/skills/**/SKILL.md` - repo level skills
	- vendor agnostic concept, but vendor specific folder
	- supports more features than commands e.g. secondary files like how tos and scripts