---
title: Accelerate
subtitle: "The Science behind DevOps: Building and scaling high performing technology organizations"
authors:
- "Nicole Forsgren, PhD."
- "Jez Humble"
- "Gene Kim"
---
# Accelerate

## Preface

- **pg. xxii**
	- 23,000 survey responses
	- 2,000 orgs
	- multiple size orgs (e.g. 5 employees to 10,000 employees)
	- multiple industries

## Chapter 1: Accelerate

- **page 4:** 2017 study by James Bessen of Boston University
	- TL;DR: Tech is more important to success than mergers & acquisitions / productivity
- **page 5:** Forrester Report (Stroud et al 2017)
	- 31% of "The Industry" _not_ doing necessary tech transformations (i.e. DevOps things)
- **page 6:** "Maturity Models" are limited and presume an end goal / end state
	- "linear formula"
- **page 7:** "vanity metrics" = measure without connecting it to outcomes
- **page 10:** "High performers understand that they don't have to trade speed for stability, or vice versa, because by building quality in, they get both"
	- [[MarcialWhite]] mentioned that there is an expansion of this idea on page 20

## Chapter 2: Measuring Performance

- **page 12:** measure out**comes**, not out**puts**
	- Q. How do we measure these?
- **page 13:** velocity as productivity metric => trouble
	- game the numbers
	- decrease in collaboration (pits teams together)
	- ==utilization rate== as proxy for productivity
- **page 14:** the metrics
	1. delivery lead time
	2. deployment frequency
	3. time to restore service
	4. change fail rate
- **page 16 | footnote 2**: deploy frequency is the inverse of "Batch Size"
- **page 17:** traditionally, "reliability" = time between failures
	- modern = constant change => inevitable failures
	- instead, measure time to restore
	- what % of changes to prod fail?
- **page 27:** CAB are negatively correlated with tempo and stability
---
- utilization -> 100% => lead time -> infinity
	- toxic: I told the story of IKS
- **page 51:** measurement can become a weapon
- [[Ernie Nelson]]: need to invest in this stuff. not overnight
- [[Ernie Nelson]]: need useful assessment
- Lead time: **page 14** customer request -> request fulfilled
	- how to measure this? (how does time in backlog affect this?)
	- [[Chris King]] how to account for priority?
- "Do I have all the info I need to solve this thing?"
	- if no, => thrash
	- if don't discuss => more thrash
- customers - internal vs external
	- [[Chris King]]: "external = team members"
- "Fuzzy lead time" or fuzzy frontend
	- vs. "product delivery lead time"
		- commit -> deploy
- [[MarcialWhite]]: are we even working / backlogging the correct things?
	- if cannot align ticket to strategy => trouble
	- [[Jana Hodgins]]: these measurements are meant to be accurate and trusted
		- not manipulated to get answers we want
- [[Nick Pittak]] in chat
	- DWELL TIME: in security, dwell time is time something in org before it's noticed

## Chapter 3: Measuring and changing culture

- **page 29ff:** there are 3 "levels" or org culture
	1. basic assumptions
	2. values
	3. artifacts
- **page 30ff**: Ron Westrum typology of Orgs (Westrum 2014)
	- Pathological - power oriented
	- Bureaucratic - rule oriented
	- Generative - performance oriented (focus on mission)
- **page 32:** Likert scale (surveys)
	- 1 Strongly disagree -> 7 strong agree
	- questions must be worded strongly so people can strong agree/disagree
- **page 33:** #terms Construct e.g. "Westrum organizational culture"
	- collection of data measured under a particular statistical model
	- used in surveying
- **page 38:** Team dynamics > any particular skillset
	- => best performing teams (per internal Google 2015 study)
- **page 39:** human error should be the **starting point** for investigation when failures occur, not the endpoint
	- to effect culture change, change behavior rather than trying to change thinking (Shook 2010)
- measurement can be a tool of control
- internal to team communication vs communication with external groups
- **page 35:** rules = fairness, standardized
	- i.e. Bureaucratic org is not inherently bad
	- DevOps tools without culture/process to support it is useless
	- Conway's Law

## Chapter 4: Technical practices

- **page 41:** agile including tech practices are more effective than those without
- **page 42:** Principles of CD
	1. build quality in
	2. work in small batches
	3. automate repetitive tasks
	4. pursue continuous improvement
	5. shared responsibility
- **page 44:** foundation required for CD
	1. "Comprehensive" config management (e.g. GitOps)
	2. Continuous integration
	3. Continuous testing
- **page 46:** self eval: what is in source control?
	- app code
	- system config
	- app config
	- build and config automation (pipeline)
- **page 46:** team health
	- CD => EEs identify with the org => team performance
- **page 48:** when team can choose own tools => significant impact on CD
	- (dubious, or at least there are tradeoffs)
- **page 54:** auto tests written by **devs** -> correlate with org performance
	- but no correlation if written by QA / third party
- **page 55:** trunk based development
	- (I think this will be a hard sell)
	- short lived branches
	- no "stabilization" or code freeze
- **page 56:** caveat to above, for open source

## Chapter 5: Architecture

- loose coupling, highly cohesive
- loose coupling can lead to silos
- number of people can be a force multiplier
- [[Derek Rhodehamel]]: can change own things without necessitating change elsewhere
- [[MarcialWhite]]: remember Agile Manifesto: "people over process"
- [[Chris King]]: Burnout related to how hard it is for engineer to do their jobs
	- "Failure demand" + related **page 52**
	- #terms "toil" (from SRE book) = busywork that we should be able to automate
- [[MarcialWhite]] error budgets
	- SLO
	- "build toward SRE org"
- **page 59:** DevOps and CD originated in web systems
	- does it apply to other types of systems?
		- yes, if the systems and dev teams are loosely coupled
- **page 60:** low performers are more likely with
	- custom software from another company
	- mainframe software
- **page 61:** other types of systems unaffected
	- => architecture characteristics > implementation details
- **page 61ff**: Characteristics: Deployability and testability 
- **page 62:** reducing dependency on other teams
	- change own system without creating work or needing permission from other team
	- teams must be cross functional
		- NOTE: cross functional team =/=> each IC is cross func
- **page 63:** "Reverse Conway Maneuver"
	- See link in footnote 2
- **page 66ff:** letting devs choose their own tools
	- there are pros and cons, but typically pros > cons
	- platform teams make tools
		- if they are good enough, teams use your tools

## Chapter 6: Integrating Infosec into the delivery lifecycle

- **page 69:** DevOps = poorly named because it leaves testing, infosec and product management out
	- original purpose: stop throwing over the wall and work together
	- infosec teams often poorly staffed
		- 1 infosec : 10 infra : 100 dev
- **page 70:** "shift left" on security
	- security evals during development
	- infosec people involved from day one
	- automated tests include security
	- => make it easy for devs to do the right thing
	- How does this relate to **ch 5, pg 66** re: letting devs choose their tools?
		- "pre-approved" libs vs "platform"
- **page 71:** Callout: Compliance in Federal Government
	- FISMA Act of 2002 
		- RMF = Risk Management Framework
	- https://cloud.gov
	- https://18f.gsa.gov/
- **page 72:** high performers spend 50% less time remediating security issues compared to low performers
	- because security is built into the SDLC vs after the fact
- **page 71:** Rugged Movement
	- Rugged Manifesto
	- [[Derek Rhodehamel]] responsibility and ownership of own process
	- https://ruggedsoftware.org

## Chapter 7: Management Practices for Software

- **page 75:** LEAN, from Toyota
	- adapted as Lean Software Development books by Mary & Tom Poppendick
- **page 76:** components
	- limit WIP
	- visual feedback / dashboards
		- current work status, including defects and key metrics
	- feed prod data back into decision making
- **page 79, 80:** CAB doesn't work
	- lack of familiarity
		- difficult to have true understanding of the complexity secondhand
	- instead: peer review and pipelines
- **page 81:** CAB = "Risk management theater"
	- for ext. risk mgt, governance > CAB

## Chapter 8: Product Development

- **page 83:** "faux agile"
- **page 84:** Lean product development practices
	1. small batches
		- allows you to test assumptions along the way
		- zoom out
			- what are we trying to achieve with small batches? e.g. reduce waste
	2. flow of work visible
	3. seek customer feedback
	4. dev has authority to experiment
		- lack of this => inability to innovate
	- "software delivery performance predicts Lean product mgt practices"
		- and vice versa -> "virtuous cycle"
- **page 87:** the research took 2 years: 2016, 2017
	- colloquial: "virtuous cycle" = technical: "reciprocal model"
	- user research is context-sensitive
	- users will use software in unintended ways
- planning =/=> waterfall
- my thought: devs are not "end users"
	- [[Chris King]]: value proposition is what's important
		- users are users
- [[Ernie Nelson]]: Epics are deliver milestones -> business goals
- [[Ernie Nelson]]: how to do LEAN UX?
	- how to handle planning and UX for small batches with PO-by-committee?
- shifting left on security
	- security audits
	- back in security
		- trying to meet security standards before even deploying to infra
	- is a separate security team like CAB?
		- "audit" doesn't mean "stage gate"
	- design reviews, architecture reviews
	- sensible defaults

## Chapters 9-11 discussion, Sept 16, 2022

- anyone can be a leader, not just managers
- **pg 120:** cannot achieve goals with only leaders
- **page 107:** IC feeling disconnected from what they build
	- **Ch 9:** burnout
	- **Ch 10:** find value in work
	- **Ch 11:** vision that leads to finding value in work
- struggle between hopeful and hopelessness
	- want to see improvement vs speed that those changes happen
- **page 109:** Inspirational communication
	- "NPS" = Net Promoter Score
	- out metrics are only as good as our data
- deployment pain
	- one off pain of indiv deployment
	- over complex deploy process
	- with many moving parts
- build intelligence into application
	- defend self
	- report errors
- [[Chris King]]: Simplicity comes through standardization
	- one offs cause most pain
	- observability includes our pipelines
- how to make visible the impact of tech debt?
- **page 113:** "Human Centered Tech"
	- how "hard skills" and "soft skills" work together?
	- we need both

## All of Part 2 (~40 pages) - 2022-09-30

- "latent constructs" ~ otherwise intangible thing
- [[MarcialWhite]] uncover requirement of business that was not directly matching what individual engineers asked for
- **page 134:** populations and samples and why they're important (gray box)
- **page 169:** Ch. 15 - the data for the project
- **page 140:** Classification analysis
	- did perspective change as went through?
	- do companies that considered themselves mature still consider themselves mature 3 years later?
- book rec: The Lean Startup_ by Eric Ries
- Which orgs did they wish they had included?
- Spanning Tree Protocol (STP)
	- written by Radia Perlman
		- mathmetician, no interest in programming but wrote one of the most common networking protocols
		- see Reddit AMA

