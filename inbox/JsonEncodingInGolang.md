---
tags: []
title: JSON encoding in Golang
---
- `encoding/json` package
- https://pkg.go.dev/encoding/json#Marshal
- use `json:` [[golang-struct-tags|struct tag]]
	- arg to tag is the name of the field when rendered as json
	- add `,omitEmpty` to tag arg to hide from output when value is the zero value of the type
	- use `-` as the arg to omit entirely