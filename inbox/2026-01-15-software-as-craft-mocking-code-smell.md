---
created: 2026-01-21T10:42:22-08:00
date: 2026-01-21
title: '"Mocking Frameworks are Code Smells" by Paige Watson (2025)'
tags:
  - SourceNotes
url: https://softwareascraft.com/posts/mocking-frameworks-are-code-smells/
---

This is the entire first paragraph, and the central claim.

> If you need a mocking framework, your design is broken.

- claim: Mocking libraries explicitly couple test to implementation
	- e.g. changing a logging framework requires changing every single test that mocks the logger
	- not sure I totally buy this, outside of tests that call `verify`. OTOH, with strict stubbing, changing dependencies could lead to `UnnecessaryStubbingException`s.
- Recommends explicit test doubles
	- They make bloated interfaces clear due to all the `throw new UnsupportedException(...)`
	- They are real implementations of the interface rather than runtime reflection things.