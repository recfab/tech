---
created: 2024-08-22T08:41:40-07:00
title: Components of git status segments in a ZSH/P10K prompt
tags: 
aliases:
---
Related pages

- [[git]]
- [[ZSH]]
- [[P10K]]

P10K uses a custom C++ binary called `gitstatus` to add status information to the git segment of the prompt because it is much faster than the built in `git status` command.

The file [gitstatus.prompt.zsh](https://github.com/romkatv/powerlevel10k/blob/master/gitstatus/gitstatus.prompt.zsh) in the P10K repository has the following comment, showing what the symbols in the prompt mean.

```shell
#   master  current branch
#      ⇣42  local branch is 42 commits behind the remote
#      ⇡42  local branch is 42 commits ahead of the remote
#      ⇠42  local branch is 42 commits behind the push remote
#      ⇢42  local branch is 42 commits ahead of the push remote
#      *42  42 stashes
#    merge  merge in progress
#      ~42  42 merge conflicts
#      +42  42 staged changes
#      !42  42 unstaged changes
#      ?42  42 untracked files
```

## References

- https://github.com/romkatv/gitstatus