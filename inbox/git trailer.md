---
created: 2025-05-22T13:39:51-07:00
day: "[[2025-05-22]]"
docs-url: https://git-scm.com/docs/git-interpret-trailers
---
# git trailer
- A key-value pair at the end of a commit message
- examples
	- `Signed-off-by`
	- `Coauthored-by`
	- `on-behalf-of` (GitHub uses this in the UI and it must be an org that you have access to)
- a "trailer" goes at the end of a commit message and looks like RFC 822 e-mail headers
	- e.g. `Signed-off-by: Alice <alice@example.com>`
- `trailer.*` in git config and use with `--trailer`
	- e.g. `trailer.sign.key` lets you use `--trailer="sign: foo` on git commit command
