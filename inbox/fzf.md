---
created: 2025-09-05T10:49:33-07:00
---
# fzf

> 🌸 A command-line fuzzy finder


## Environment Variables

# `FZF_DEFAULT_COMMAND` 

The command that's run by default by FZF in order find the files, which it then filters.

https://github.com/ohmyzsh/ohmyzsh/blob/677f5010daf226509cc19d7244a689df82820c82/plugins/fzf/fzf.plugin.zsh#L270

I don't understand all the code here, but the default is 

```sh
export FZF_DEFAULT_COMMAND='rg --files --hidden --glob "!.git/*"'
```


## References

- <https://github.com/junegunn/fzf>
