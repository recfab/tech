---
created: 2024-10-18T13:05:47-07:00
extracted_from: "[[2024-10-18]]"
title: The Absolute Best Intro to Monads For Software Engineers - YouTube
url: https://www.youtube.com/watch?v=C2w45qRc3aU
---
- allow to chain operations while handling plumbing/busywork behind the 
- components
	- Wrapper type
	- function to map input to wrapper type
	- function to run transformations (bind)
- Normal land vs Monad land
	- I think Scott Wlashin's intro used the same language
	- alternate between "lands" such that the user can pretend monad land doesn't exist
- Writer monad abstracts the accumulation of log data
- Future is another monad
- Lists are monads
	- they abstract branching computation
	- `run` = flatMap