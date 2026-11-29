
## Philosophy

- modular vs. monolithic
- do one thing and do it well
- composable
- output of one program becomes input to another
- avoid scope creep - keep it small, and make a _new_ tool

## Predefined Environment variables

### `EDITOR`

- Value must be an editor application that can be used from the command line
- QUESTION: How do you handle flags?
	- [[git]] handles `code --wait` fine, but `$EDITOR` doesn't

### `PATH`

## References

- [Unix Philosophy](https://en.m.wikipedia.org/wiki/Unix_philosophy) on _Wikipedia_
- O'Reilly Unix Power Tools, Third Edition, [Section 35.5](https://docstore.mik.ua/orelly/unix3/upt/ch35_05.htm)
- 