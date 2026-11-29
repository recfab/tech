---
created: 2024-08-14T16:42:05-07:00
extracted_from: "[[ES-127]]"
title: Reverting faulty commits with Git
aliases:
tags:
up: "[[git]]"
---
- [x] Read  [due:: 2024-07-10]
- Reading this based on `git revert` man page under the `--mainline parent-number` flag
	- "Reverting a merge commit declares that you will never want the tree changes brought in by the merge. As a result, later merges will only bring in tree changes introduced by commits that are not ancestors of the previously reverted merge. This may or may not be what you want."
- Pretty sure this guidance amounts to the following
	- Revert the merge commits (there are 2 of them in this case, because I pulled `yn-es-127` into [[dev-esource-useast1]] on two occasions)
	- When ready to deploy again, first Revert the Revert, to get those original changes, then pull again to get the newer changes
- This is required because Reverting a Merge Commit apparently means "I never want to see these changes again", so pulling again would only bring in newer changes.
	- this is because reverting means creating a new commit that undoes the changes of the original commits, so when you merge again, the original commit is still there so it can't be brought in again.
- GitHub PRs have a "Revert" button which will create a new PR which reverts those changes
## References

- [git/Documentation/howto/revert-a-faulty-merge.adoc at master · git/git · GitHub](https://github.com/git/git/blob/master/Documentation/howto/revert-a-faulty-merge.adoc)