---
aliases:
  - Golden Master Test
  - Golden Master Testing
  - Characterization Testing
---
- it's a way to codify existing behavior of a system such that it can be refactored safely
- mostly used in legacy code bases that aren't written to be testable via normal unit testing patterns
	- often, the goal is to refactor the code to enable more traditional testing patterns
	- once of those tests are in place, you can delete the golden master test
- the behavior being codified by such a test is not necessarily the _correct_ behavior; just the _current_ behavior
- Overlap with Snapshot testing
	- can be implemented by capturing the output (e.g. logs) of the system as a snapshot, and having the test compare subsequent runs against this known output.

## References

- [Characterization test - Wikipedia](https://en.wikipedia.org/wiki/Characterization_test)
- [Surviving Legacy Code with Golden Master and Sampling - The Code Whisperer](https://blog.thecodewhisperer.com/permalink/surviving-legacy-code-with-golden-master-and-sampling)