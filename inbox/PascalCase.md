---
tags:
  - NamingConventions
aliases:
  - UpperCamelCase
---
## `PascalCase`, a.k.a. `UpperCamelCase`

A variant of [[camelCase]] that always starts with an uppercase character.
## Common uses

- Class/Type/Trait names in a whole bunch of languages, including Python, Rust, C#, Java, JavaScript
- Also used for methods and member variables in C#

## pros and cons

- [p] [[double-click-to-select]] friendly.
	- [p] On Obsidian mobile, I often start brain dumping into an outline note, and afterward go back and add a reference to a project or area note to the beginning to the top level bullet.
		- e.g. I type `- lorem ipsum dolor` as the first line, maybe add some details as sub bullets, then go back and edit the starting bullet to be `- [[SomeProject]]: lorem ipsum dolor`.
		- Without DoubleClickToSelect friendly note names the workflow is either
			- Type the name of the note, followed by colon, then double tap the first word, extend the selection up to the colon and tap the `[]` toolbar button.
			- Tap the `[]` toolbar button, choose a note, then navigate to between the ending bracket of the wiki link and the beginning of the first word, then type colon, space. 
		- With DoubleClickToSelect friendly note names, the workflow is 
			- type the name of the note, colon, space, then double tap the note name, followed by the `[]` toolbar button.