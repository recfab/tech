---
tags:
  - Video
up: "[[NoBoilerplate]]"
url: https://www.youtube.com/watch?v=dFkGNe4oaKk
title: Oxidize Your Life
---

- speed up compilation
	- `sccache` 
		- caches build dependencies
		- `RUSTC_WRAPPER=sccache cargo install {package}`
- shell
	- `nu`
		- inspiration from PoSH, functional languages
		- each input is something with structure, not just text streams
	- `coreutils` (`uutils` ?)
		- rewrite it in rust meme
		- could theoretically use the same userland across all platforms
	- `starship`
	- `du-dust` (du + rust)
	- `bat` (the cat with wings)
		- transparently behaves like `cat` when it detects non-interactive use => safe to alias
	- `zellij` and `mprocs` = kind of like tmux
	- `ripgrep` replaces find and grep in one tool
		- build on Rusts Regex engine
- Development
	- `bob-nvim` = neovim version manager
	- `gitui`
	- `irust`
		- `cargo install evcxr_jupyter`
	- `bacon`
		- reruns cargo commands
		- complement to an LSP editor
	- `cargo-info`
	- `ncspot` = ncurses based spotify client
	- `porsmo` = pomodoro timer
	- `speedtest-rs`
	- `wiki-tui` = CLI wikipedia client
	- `rtx-cli`
		- "asdf rust clone" 