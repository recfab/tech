---
url: https://www.youtube.com/watch?v=_w6TwnLCFwA
tags:
  - SourceNotes
up: "[[DaveFarley]]"
title: GitFlow is a bad idea by Modern Software Engineering (2021)
---

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/_w6TwnLCFwA?si=eBAZ15urXYAx8xKq" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

> [!quote]
> You aren't really continuously integrating if you aren't merging to trunk at least once per day
> 
> - Dave Farley, "GitFlow is a Bad Idea", 10m20s

> [!quote]
> GitFlow adds all these other branches. Branches, by definition, are designed to isolate or hide change. [[Continuous Integration]] by definition, is designed to expose changes. These are kind of mutually exclusive ideas
> 
> ibid, 10m30s

- "GitFlow prevents real CI"
- "What is GitFlow and why is it incompatible with CI/CD?"
- invented in 2010
	- same year that the CD book was published
- branches used: 
	- develop and master
	- releases
	- hotfixes
	- feature branches
- how it works against CI
	- CI is about establishing/maintaining a shared and accurate view of the state of the system
	- cites the C2 wiki: "What if engineers didn't hold on to modules for more than a moment? What if they could make their (correct) change, and presto! everyone's computer instantly had that version of the module"
	- checking mult times per day that our changes work together
	- also cites the C2 wiki again, with the quote I have listed in [[ContinuousIntegration]]
	- With GitFlow, which branch is the shared/accurate view?
		- hotfixes may not be merged into develop
		- or decided not to release some changes that went into develop
		- keeping develop and master in step is a lot of work and many teams do that work, but if they are so close anyway, what si the purpose of having both?
			- that inherently risks thm being out of step
	- use the VCS to handle this for us
	- release, hotfix and master branches are all about managing change into production
		- that's important so make that part of the evaluation
- He repeatedly states that you should merge into trunk once per day "by definition"
	- only merging once you think your change is ready is "crap feedback"
	- most sensible way to up the rate of merging to master is to eliminate the develop and hotfix branches, and now we're back to [[Continuous Integration]]
- what about feature branches?
	- he argues you shouldn't branch at all and has several videos on that topic
	- would prefer to find out that changes aren't safe to release close to when you make the change
	- getting back to safety requires extra work
		- faster feedback means the divergance is smaller
	- Safety means that the changes are releasable
		- that is what CI was invented to solve
	- perfect world = constant feedback
	- "most experts" consider daily as the baseline for CI
	- if a feature takes less than a day, what's the point of the branch?
	- longer than a day leads to 
- Dave's workflow
	- work in local copy of master
	- commit frequently, usually after the test passes
	- after every local commit, push to origin/master
- GitFlow adds all these other branches
	- (isolation quote above)
- first hit on google is an Atlassian page, which describes it as a "legacy workflow"
- mentions the change made to the article
	- that notice mentions GitHubFlow, which is a feature branch model
	- Dave does not recommend GitHubFlow and calls out the fact that testing isn't mentioned in either of the GitFlow or GitHubFlow models
		- He argues that GitHubFlow papers over issues for teams that don't have good automated testing practices
		- That's part of the purpose of these workflows: time for evaluating changes
		- even thorough testing means you are evaluating something different than what ends up in prod and so isn't definitive
- CI makes developers nervous because "we are exposing changes before developers are finished with the features they are building"
	- CI forces incremental approach
- CI works for not just SaaS, but some of the largest systems in the world
- Data shows that CI works better, but requires adapting how you work