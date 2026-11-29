---
title: 2018 DevOps Days - Seattle
---
https://devopsdays.org/events/2018-seattle/welcome/

April 24 - 25, 2018

## Day 1 - 1:00 PM - Leadership Lessons from the Agile Manifesto

@anjuan

- Hero's Journey
	1. Call to Adventure
	2. Extreme trials
	3. Transformation
	4. Road back
- mentor who has had this journey before
- 📚 _The Hero with a Thousand Faces_ by Joseph Campbell
- 📚 _21 Irrefutable Laws of Leadership_
- 📚 _Leadership_ by James M. Burns
	- Transactional vs transformative leadership
	- code smells but for leadership / influence
- Lesson: "Preserve dignity at all costs"
	- dignity outranks the chain of command
	- **has to be spoken**
- Lesson: "working always ships faster than perfect"
- Lesson: "customers trust colleagues, not contracts"
- Lesson: "Don't fear surprises: fear inflexibility"
- (I don't recall why this next set of bullets start with "I#")
- I1. optimize for recovery and repair over avoiding problems
	- blamelessness is key
	- assume good intent
	- 2 way connection
	- non-violent communication
- I2. Change delivery culture
	- rapid delivery
	- prod != going to customer
	- products and projects, not programs
	- cross functional roles
- I3. buzzword bingo
	- buzzwords complicate things
	- people are not "resources" (or "ninja" or "rockstars")
		- dehumanizing
	- use plain language
		- more clear
- I4. Failing gloriously
	- MVP vs vision & risk
	- risk doesn't have to be had
		- just have to know how it fits into the equation
	- failure is a people problem, not a tech problem
		- tech just does what it's told

## 2:40 PM - Fear of flying - myths, etc re: serverless

- `t2.nano`
- `m4.large`
- (this is really all the notes i have from this session: 2 ec2 instance sizes...)

## 3:30 PM - DevOps in a Cloud Native World

- exploit the cloud model
- C.A.L.M.S.
	- culture
		- Freedom to fail
		- Ideas from anyone
	- automation
	- lean
		- manufacturing processes
		- removing waste from processes
	- measurement
		- performance metrics
		- process metrics
		- people metrics
		- focus on goal vs. where we are?
	- sharing
		- inter and intra
		- improve overall industry
	- pivotal.io
- cloud native improves DevOps
	- automation as first principle
	- infrastructure as code
		- containers
		- less fragile than config management
		- e.g. gitops
	- orchestration from the start
	- automatic circuit breakers
- e.g. prometheus
- distributed tracing
	- bottlenecks
	- sources of failure

# Day 2 - 11:20 AM - "Transform security with DevOps" or "Transforming the rest of your biz with security"

- compliance, control and audit
- set of regs
	- PCI
	- HIPAA
- people/roles (in my original paper notes, this was a little doodle of stacked rectangles or something. not really sure what it was supposed to be)
	- compliance officer
	- ops
	- security office
	- auditor
- DevSecOps
- which licenses can we use
- compliance as code
	- like infra as code
- Ansible hardening (implements STIG) & INSPEC (extension for rspec for compliance testing)