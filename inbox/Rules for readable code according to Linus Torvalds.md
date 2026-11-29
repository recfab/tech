---
created: 2024-11-11T15:03:58-08:00
extracted_from: "[[2024-11-08]]"
---
- tabs or indentation are 8 characters, 2 or 4 makes you an asshole
	- over nesting of indentation that pushes the code off to the right of the screen is a warning
- never break user visible strings or log messages -- otherwise cannot grep the code for that string
	- can break up with concatenation as long as on one source code line
- max function length is inversely proportional to the complexity
- code comments are for the what or the why, not the how
	- if you have to explain how it works, refactor the code to be clearer
- Write self documenting code
- Avoid magic numbers; use descriptive named constants instead
- Avoid too many function params e.g. to create a user
	- easy to transpose the order
	- instead, make an object and use builder pattern

## References

- [Linux kernel coding style — The Linux Kernel documentation](https://www.kernel.org/doc/html/v4.10/process/coding-style.html)
- [Linus's Laws of Writing Readable Code - YouTube](https://www.youtube.com/watch?v=d6PG6xdoU4c)
- [3 More Laws of Writing Readable Code - YouTube](https://www.youtube.com/watch?v=8sWDThdFFyI)