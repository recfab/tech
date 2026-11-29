---
id: "202402081233"
created: 2024-02-08T12:33:43-08:00
---
# AI For Everyone by DeepLearningAI (Coursera)

https://www.coursera.org/learn/ai-for-everyone/home/welcome

The "Week N" structure is from the course; it is not necessarily when I actually completed that content.

## Week 1

### Week 1 Course notes

![[W1.pdf]]

### 1.1 Week 1 Introduction

- Andrew Ng of DeepLearning.ai
- excitement and hype
- actually 2 separate ideas
	- #terms ANI = narrow = do one thing, one trick pony
	- #terms AGI = general = do anything a human can do
- Progress in ANI => fears about AGI
	- AGI is very far away
- Will learn 
	- what types of data are useful and which are not
	- What are the capabilities of Machine learning
		- will learn about success as well as failures
	- Deep learning, neural networks for narrow (ANI) tasks
	- Bias

### 1.2 Machine Learning

- https://www.coursera.org/learn/ai-for-everyone/lecture/5TPFo/machine-learning
- Types
	- Supervised Learning
		- Input (A) -> Output (B) mapping
		- examples: `input -> output: use case`
			- email -> spam?: spam filtering
			- audio -> text transcript: speech recognition
			- English -> Chinese: machine translation
			- ad, user info -> will click: online advertising
			- image, radar info -> position of other cars: self driving car
			- picture of phone -> defect?: visual inspection
		- been around for many decades but taking off recently. why?
			- traditional AI had a performance cliff, where more data stops leading to better performance
			- neural nets have much better characteristic with higher ceiling
				- larger neural nets have better performance than smaller ones
				- "Big Data"

### 1.3 What is Data?

- https://www.coursera.org/learn/ai-for-everyone/lecture/dLSWR/what-is-data
- Can cut up the data many ways to build our input-output mappings
	- e.g. size of house (sqft), num bedrooms -> price
	- reverse it: budget -> how much house can you afford
- There are a lot of cats in machine learning
	- image -> is cat? was an early example in testing and it stuck
- Acquiring data
	- Manually labeling
	- Observing behaviors
		- observing when certain temperatures and pressure lead to part failure in a machine assembly in order to predict when should do maintenance
	- Download from websites or partner
- Use and mis-use of data
	- Do not wait for perfect data to kickoff AI work
		- AI team can take what data you do have and help figure out what other data might be helpful to collect for your use case
	- More data is generally better than less, but don't assume all data is valuable
		- don't acquire data for own sake
	- Data is messy: garbage in, garbage out
		- incorrect labels
		- missing values
		- multiple types of data
			- images, audio, text = unstructured data
			- structured data = database, spreadsheet

### 1.4 The Terminology of AI

- Machine learning vs data science
	- ML = A -> B
		- running AI system, serving thousands of users
		- defn: "Field of study that gives computers the ability to learn without being explicitly programmed" - Arthur Samuel (1959)
			- wrote a checkers program that could play better than he does
	- Data Science
		- team analyze data set in order to gain insight into the data to help make business decisions
		- extracting knowlege and insights from data
			- output is often a slide deck
	- example from online advertising
		- which ad you are likely to click on = ML
		- the travel industry isn't buying ads, but could have sales reach out = data science
- Deep learning
	- e.g. want to predict housing prices
	- ![[Pasted image 20240215100711.png]]
	- the blue dots are called "neurons"
	- Deep learning turns out to be better branding than neural network
	- the brain is the inspiration for neural networks, but it's just inspiration, not how actual brains work
- AI has many tools
	- ML and data science
	- Deep learning
	- Unsupervised learning
	- reinforcement learning
	- graphical models
	- planning
	- knowledge graph
	- etc.

### 1.5 What makes and AI Company?

- What makes a company good at AI?
- a lesson from the rise of the internet
	- internet era
		- a shopping mall with a website != internet company
		- A/B testing
		- short iteration time
		- decision making pushed down to engineers and other specialized roles
	- AI era
		- any company + deep learning != ai company
		- strategic data acquisition
		- unified data warehouse
		- pervasive automation
		- new roles (e.g. MLE) and division of labor
- becoming good at AI is a systematic process
	- exec pilot projects to gain momentum
	- build an in-house ai team
	- provide broad AI training
	- develop AI strategy
	- develop internal and external comms

### [IMPORTANT] Have questions, issues or ideas? Join our Forum!

https://bit.ly/42cRr9O

Just saving the link right now. I can sign up later if needbe

### 1.6 What machine learning can and cannot do

- want to develop an intuition about this
	- need to be able to eval whether a project is feasible
	- easy to fall into position of overinflated expectations based on all the success stories. failure stories don't get published.
- imperfect rule of thumb: "anything you can do with 1 second of thought, we can probably now or soon automate" with Supervised Learning
	- counter example: a human cannot do market research and write a market report in 1 second
- example: input text = "The toy arrive two days late, so i wasn't able to give it to my niece for her birthday. Can I return it?"
	- Feasibility depends on what you want to do with this input text
	- feasible: Routing the email to the correct department
	- not feasible: Generating a complicated response text, with empathy, for every piece of email you might receive
		- "Oh, sorry to hear that. I hope your niece had a good birthday. Yes, we can help with..."
		- What happens if you try anyway?
			- input: user email -> output: 2-3 paragraph response
			- 1000 examples - not enough data
			- even 10,000 or 100,000 examples might not be enough
- What makes a ML problem easier?
	- learning a "simple" concept
		- "simple" meaning that "less than a second" rule
	- lots of data available
		- both input and output mappings. you need both

### 1.7 More examples of what machine learning can and cannot do

- feasibility study of self driving car
	- can do: take a picture of what's in front of you and determine position of toher cars
	- cannot do: take picture, and output intention of a human gesturing at you
		- input: short video of gesture -> output: intention of gesture
		- difficult to have enough data to "capture the richness of human gestures"
			- even people have a hard time figuring this out
		- examples
			- construction worker holding up hand to indicate you should stop
			- hitchhiker with their thumb out
			- cyclist giving a turn signal gesture
		- this is a safety critical system so it had to be highly accurate
- case study: x-ray diagnosis
	- can do: diagnose pneumonia from ~10k labeled images
	- cannot do: diagnose pneumonia from 10 images of a medical text book chapter explaining pneumonia
		- a human can get a sense of things from this
		- a computer cannot and figuring out the A->B mappings is also difficult iwht such small amount of data
- Strengths and weaknesses of ML
	- works well when
		- simple concept
		- lots of data
	- works poorly
		- complex concepts from small amounts of data
		- asked to perform on new types of data
			- even input images from other circumstances might muck this up e.g. a different hospital has tech that always have patients lie on an angle or something
			- a human doctor would likely recognize that the image is at an angle
- Even the presenter needs a weeks of exploration/research to determine feasibility

### 1.8 Non-technical explanation of deep learning (Part 1, optional)

- Demand prediction for T-shirt company
	- price vs demand curve is perhaps the simplest neural network
		- A: Price -> B: Demand
		- a single "artificial neuron"
	- a more complex version that accounts for price, shipping cost, marketing and material
		- 4 artificial neurons
			- neuron: Price + Shipping cost -> "Affordability"
			- neuron: Marketing -> consumer awareness
			- neuron: Marketing + Material and maybe price -> perceived quality
			- neuron: Affordability + Awareness + Perceived Quality -> Demand
		- ![[202402081233-coursera-ai-for-everyone 2024-02-16 14.30.26.excalidraw]]
	- 10,000+ neuron networks are common
	- network is responsible for figuring out what the blue neurons actually do

### 1.9 Non-technical explanation of deep learning (Part 2, optional)

- Face recognition
	- you see a picture, the computer sees a grid of brightness values, rgb values, etc of individual pixels
	- 1000x1000 pixel image = 1,000,000 pixels
		- b/w = 1,000,000 values
		- rgb = 3x that (for each of r,g,b)
	- if you map input images to an identity, the network will figure out the neurons in the middle

## Week 2

### Week 2 course notes

![[W2.pdf]]

### 2.1 Week 2 Introduction

- Starting an AI project
	- Workflow
	- Selecting projects
	- organizing data and team

### 2.2 Workflow of a machine learning project

- Using running example of Speech Recognition
	- using Amazon Echo for example
- Determine when user says "Echo" or "Alexa"
	- audio clips: record audio of people saying one of these words, AND of other words
	- train the model
		- A -> B mappings
		- Iterate - the model will probably not be right at first
	- deploy model to test users
		- When ship it, get new data and find gaps
		- for example, American vs British accents
		- so need to maintain/update the model
- Example: self-driving car
	- Collect data
		- input: pictures of cars
		- output: pictures of cars with red boxes around the cars to indicate position
	- Train the model
		- iterate many times until good enough
	- Deploy model
		- get data back and maintain/update the model
			- e.g. need to identify golf carts

### 2.3 Workflow of a data science project

- Example: optimize a sales funnel
- curr workflow: Visit website -> Product page -> shopping cart -> checkout
- Collect data
	- When different users go to webpages
		- Can derive some data, e.g. country based on IP address
- Analyze data
	- discover/think international customers are deterred by shipping costs based on many people getting to the checkout page but not progressing past it.
	- or they see blips in sales data during certain times of year, or of day
		- yearly holidays mean people are buying gifts so maybe are skipping your product
		- in markets that have a siesta, don't want to advertise during that time since fewer people will see it
- Suggest hypotheses/actions
	- deploy changes
	- re-analyze new data periodically
- Another example: manufacturing line
	- workflow: mix clay -> shape mug -> add glaze -> fire kiln -> final inspection
	- Collect data
	- Analyze data
		- warmer in afternoon so need to adjust temp based on time of day
		- increased defects based on some set of circumstances

### 2.4 Every job function needs to learn how to use data

- digitalization of society
	- favoring digital records over paper records more and more
- use case: visual inspection
	- ML can take (A: pictures of coffee mugs -> B: is broken?) as input
- use case: optimize recruiting funnel
	- Data Science
		- email outreach -> phone screen -> onsite interview -> offer
	- ML
		- Resume -> should contact
	- there are ethical concerns with this use case
- use case: Marketing 
	- DataScience: A/B testing
	- ML: Recommendations

### 2.5 How to choose an AI project (Part 1)

- Important to know what AI can and cannot do and understand the intersection with what is valuable for your business
- Brainstorming framework
	- automating tasks rather than automating jobs
	- what are the main drivers of business value?
	- what are the main pain points in your business?
		- which of these can be solved with AI?
- You can make progress even without big data
	- more data almost never hurts
	- data makes some bizzes e.g. web search, more defensible
		- e.g. google analyses rare queries and tracks what was clicked to provide better recommendations
	- can still make progress with small data sets
	- amount of data needed is problem dependent

### 2.6 How to choose an AI project (Part 2)

- due diligence
	- intersection of "What AI can do" and "Valuable for business"
- technical diligence
	- ensure really is feasible
	- can AI system meet desired performance
	- how much data is needed and do you have a way to get that data
	- engineering timeline
- business diligence
	- Will it lower costs?
		- automating more tasks?
		- more efficient at existing tasks?
	- increase revenue
	- launch new product or business
- ethical diligence
	- some projects make money, but won't improve society, or even make it worse
- build vs buy
	- hardly anyone builds their own hardware
	- ML can be in-house or outsourced
		- outsourcing might get you access to talent you wouldn't otherwise have
	- Data Science projects are more commonly in-house
	- generally, avoid building industry standard things
		- "Don't sprint in front of a train"
		- The industry standard is the train
		- you can only outrun a train for so long

### 2.7 Working with an AI team

- if don't have AI talent, take an intro course or two to help you get started
- Specify your acceptance criteria
- example: Goal: detect defects with 95% accurace
	- need dataset on which to measure accuracy
	- #terms "test set" = a dataset provided to AI team on which to measure their performance
	- often want AI systems that operate up to percentage, rather than "always"
- How AI teams think about data
	- #terms training set
		- pictures of coffee mugs -> okay/defective
	- test set has known answers.
		- you can pass these to the ML algo to compare against expected answer and develop an accuracy percentage
	- Some AI teams will require 2 test sets
- Pitfall: expecting 100% accuracy
	- ML still has limitations
	- insufficient data
	- data is messy and could be mislabeled
	- ambiguous labels
		- picture of a coffee mug that has a small scratch, but is labeled as OK
		- is it mislabeled?
		- is it a small enough scratch that it should not be marked defective

### 2.8 Technical tools for AI teams (optional)

- opensource frameworks
	- ML frameworks
		- PyTorch
		- TensorFlow
		- Hugging Face
		- PaddlePaddle
		- Scickit-learn
		- R
	- Research publications
		- Arxiv (pronounced "archive")
	- Repos
		- GitHub
			- e.g. https://github.com/ageitgey/face_recognition
- CPUs and GPUs
	- GPU: historically for graphics in games
		- powerful for building large neural networks
		- NVidia, Quallcomm, Google
- Cloud vs on-prem
	- much of the world is moving to cloud
- Edge deployments
	- putting a processor right where the data is collected
	- e.g. self-driving car cannot wait for a response from a cloud server to decide to stop, assuming it even has network access

## Week 3

- Watching mostly in background so notes will be sparser here

### Week 3 course notes

![[W3.pdf]]

### 3.4 Example roles of an AI team

- Software engineers
	- developing the software that consumes the model
- ML Engineer
	- develop software that trains the model (A->B mappings)
- ML Researcher
	- extend state-of-the-art in ML
- Applied ML Scienctist
	- combination of ML Engineer and Researcher
- Data Scientist
	- not well defined, meaning is evolving
	- examine data and provide insight
	- present to team/executive
- Data Engineer
	- Organize your data
	- saved in secure, accessible and cost effective way
- 

### Reading: AI Transformation Playbook

![[DeepLearning_AI-Playbook_v6.pdf]]

### 3.11 Survey of major AI techniques

- Unsupervised learning
	- Clustering
		- useful for market segmentation
		- e.g. potato chip sales might cluster around customers who buy many, cheaper bags of chips, vs customers who buy fewer, but more expensive bags
		- e.g. watching a lot of youtube videos and "notice" many cats
	- Supervised learning requires much more data than the equivalent of what a human would require for the same thing
	- Transfer learning
		- training car detection algorithm that now needs to also recognize golf carts may not require as many additional images as the original car detection training set
		- i.e. some of the knowledge is transferable
		- many computer vision systems are built with transfer learning
	- Reinforcement learning
		- "Good AI" vs "Bad AI"
	- Generative Adversarial Network (GANs)
		- Synthesize new images from scratch
	- Knowledge Graph
		- e.g. the info panels on google search results (JSON-LD)

## Week 4: AI and Society

#### Week 4 course notes

![[W4.pdf]]

### 4.1 Week 4 Introduction

- AI and society
	- AI and hype
		- need a realistic view of AI
	- Limitations of AI 
		- can be biased
		- Adversarial attacks
			- for example, people deliberately trying to bypass spam filters
	- AI, developing economies and jobs

### 4.2 A realistic view of AI

- "Goldilocks rule for AI"
	- be neither too optimistic
		- AI will solve all of humanities problems and create utopia
	- not too pessimistic
		- super intelligent/sentient killer AI can lead to human extinction
	- Just right
		- AI is a powerful tool but has limitations. 
		- we can mitigate its potential harms
- Limitations
	- performance limitations
	- explainability is hard (but sometimes doable)
		- many systems are black boxes and the ai cannot explain its reasoning
		- there is work in this domain
			- for example, an AI that reviews X-rays and determines that the patient has a collapsed lung might provide a heat map that shows the problem area
		- humans are also not great at explaining how we make many determinations
			- e.g. how does a human determine that something is a coffee mug?
	- biased AI through biased data
	- adversarial attacks


### 4.3 Discrimination and Bias

- Research project at MS showed that when AI learns from text on the internet, it can learn unhealthy stereotypes
	- A: `Man : Woman as Father : ???` -> B: `Mother`
	- A: `Man : Woman as King : ???` -> B: `Queen`
	- but then A: `Man : Computer programmer as Woman : ???` -> B: `Homemaker`
- how does this work?
	- data stored as numbers based on statistics in the training corpus (usually way more than two but it makes the example easier)
	- `Man (1,1)`
	- `Computer programmer (3,2)`
	- `Woman (2,3)`
	- The AI plots these on graph and builds a parallelogram
	- So `Man -> Computer programmer` is over 2, up 1
	- The AI will say `Woman -> ???` must also be over 2, up 1 and look at whatever is at `(4,4)`
	- Citation: Bolukbasi et a. (2016). _Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings._
- Why bias matters
	- hiring tool that discriminated against women
	- facial recognition working better for light skinned than dark skinned individuals
	- bank loan approvals offering higher interest rates based on race
	- Toxic effect of reinforcing unhealthy stereotypes
- Combatting bias
	- technical solutions
		- e.g. "zero out" the bias in words
			- these systems use a lot of numbers and some of those numbers correspond to biases. if you set them to zero, the bias diminishes
		- Reduce the bias in the input data
			- e.g. making sure your corpus includes many genders, ethnicities, etc.
	- transparency and auditing process
		- checking how accurate the answers are so you can fix the problem
	- diverse workforce
		- more diverse points of view lead to less bias
		- bias is often invisible and more diversity challenges those assumptions

### 4.4 Adversarial attacks on AI

- sometimes AI systems can be fooled (esp deep learning) if someone sets out to specifically fool it
- for example taking a picture of a humming bird and changing a few pixels and now the AI thinks it's a hammer
	- the video calls this a "minor perturbation". I'm not sure if this is just his word or a technical term
	- another one: `Hare -- minor perturbation --> Desk`
	- AI sees things very differently and can be fooled by things that a human would never be fooled by
- Ai currently being used to filter spam, or filter hate speech
- many of these attacks rely on e.g. editing an image before uploading somewhere
- but there are also "Physical Attacks"
	- for example, a Carnegie Melon researcher designed a pair of glasses that convinces the AI that the picture is of Milla Jovavich
	- UC Berkley, and U of Michigan showed that affixing certain stickers to a stop sign convinced the AI that the stop sign wasn't there at all
	- Google showed that by placing a sticker next to a banana, it will misclassify the banana
- Defenses against these attacks
	- the defenses tend to be very technical
	- they do incur some cost, e.g. running slower
	- we do not have defenses that are "good enough"
	- some systems do not have an incentive to attack, e.g. detecting damage to coffee mugs in a factory
	- in other areas: arms race

### 4.5 Adverse uses of AI

- Deep Fakes
	- Synthesize video of people doing things they never did
	- Buzz Feed made one of these to show how it's done and marked it very clearly as a fake
	- but has obvious implications
- Undermining of democracy and privacy
	- oppressive surveillance
- Generating fake comments
	- (dead internet theory)
- Spam vs anti-spam and fraud vs anti-fraud
	- there is optimism here because more people care about filtering spam than do people who want to bypass the filters

### 4.6 AI and developing economies

- "ladder"
	- agriculture
	- textile
	- "components" manufacturing
	- low end electronics
	- higher end electronics
	- vehicle mfg
- many of the lower rungs of the ladder are susceptible to automation
	- fewer opportunities
- can AI also create a "trampoline" to bypass the early rungs of the ladder
	- "leapfrog"
	- e.g. most in the USA had landlines so transition to mobile took a long time
		- many developing economies skip straight to mobile
	- entrenched credit card system vs mobile payments
	- online education
- advice: focus on ai to strenghten a coutnries vertical industries
	- for example, don't bother making a new search engine. That's old hat
	- but if country has a coffee bean industry, can focus ai work there
- public / private partnerships to accelerate development

### 4.7 AI and Jobs

- "ai is automation on steroids"
- can automate many things we couldn't do before
- how many jobs displaced vs new jobs?
- McKinsey Global Institute did a study
	- Estimated that 400-800 million jobs would be displaced by AI automation by 2030
	- Same study estimated that 555-890 million new jobs would be created in the same time frame
- Encouraging, but it will require re-skilling workers on a massive level
	- New jobs that don't exist at all right now
- Many AI engineers consider automation at the Task level, rather than Job level
	- but can look at all the recurring tasks of a job and susceptibility of those tasks to being automated and the more of those that there are, the more susceptible the job itself is to being automated
- GenAI especially increases the automatability of many jobs
- some solutions
	- "Conditional basic income": provide safety net but incentivize learning
	- building a lifelong learning society
		- the old model of "go to college for 4 years and coast for 40" no longer works
	- political solutions
- When evaluating how to do work in AI, take whatever you are knowledgeable in and apply AI to it
	- for example, the presented spoke with a radiologist who wanted to know about AI. He suggested that rather than focus on learning AI stuff on its own, learn about it in the context of radiology
