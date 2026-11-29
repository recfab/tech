---
created: 2025-07-18T11:45:05-07:00
day: "[[2025-06-23]]"
url: https://www.youtube.com/watch?v=5IUj1EZwpJY&pp=ygUcbW9sbHkgcm9ja2V0IHVuYnJlYWthYmxlIGxhdw%3D%3D
tags:
  - SourceNotes
title: '"The Only Unbreakable Law" by Molly Rocket (2022)'
---
# The Only Unbreakable Law - YouTube

> [!note]
> When I originally watched this on [[2025-06-23]], I took notes on paper.
> I am transcribing it on [[2025-07-18]], and the original notes are kind of raw, and there are still a lot of them (nearly 5 pages) so I may have missed some stuff.

- Brook's law from the Mythical Man Month
	- IIRC, adding more people to a late project makes it later
- Amdahl's Law is about parallelization
	- eventually you run out of things you can parallelize and end up with just the constants, which parallelization cannot help you with
- paper: "How do committee's invent?" by Melvin Conway (Caltech), Datamation (I think this is the name of the magazine), April 1968
	- this is the paper that "Conway's Law" came from
- an org grows big enough to split into teams
	- teams create a communication boundary, which usually ends up a barrier.
- This means that the existence of teams necessarily constrains your possible design space
	- i.e. there is a homomorphism that maps `f: org -> design`
	- "We are creating a copy of ourselves, in software"
- "You can see the org chart in the end product"
	- an asymptote in math is the value which a curve trends towards, but never reaches
	- here, the org chart is the asymptote
- The asymptote is the communication model of the org chart that produced it
- comm barriers occur at multiple levels
	- 1 person -> 2 people
	- 1 team -> 2 teams
- The higher cost comms, the less people do it which reduces iteration
	- high cost ares do not get optimized
	- low cost areas do
- We don't have a way of proving things in software
- Conway's Law is still not a law in the physics sense.
- when Conway was writing, the org chart was simpler
- legacy products carry forward and will have artifacts from every org chat ever had
- example: Volume Controls in Windows -- Conway predicted this
	- MS makes their own built in volume control
	- The Soundcard vendor (IHV in the example) also makes there own so now you have two
	- Long lived computers might pick up multiple of these
	- Molly Rocket's machine has 5
		- IHV and 4 added in various stages of windows
- "temporarily distinct teams"
- delegation to the past
	- communication with the past is expensive
- claim: programmers think delegation is "separately good" (I think he means that it's good on it's own, regardless of context)
- The LLVM operator diagram reminds of Brian Wills videos
- turn the arch diagram 90 degress and you have the org chart
- "artificial breakdown"
	- haven't figured out how to do it better
	- we mentally grapple
	- we break down a problem because we have to, not because it's good
	- if you don't understand a problem well enough to break it down, then you by definition do not know how to break it down
		- in breaking it down, you have constrained the design possibilities
		- i.e. there is a cost to breaking down a problem
- known quantity
	- no one was ever fired for managing risk
	- letting someone else take that risk is a safe choice
- "we are as fat an inflexible as you can imagine"