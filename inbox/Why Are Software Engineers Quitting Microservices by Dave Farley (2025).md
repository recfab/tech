---
created: "2025-11-04T17:41:18-08:00"
day: "[[2025-11-04]]"
---

https://www.youtube.com/watch?v=KSiW6lJr7O0

mentions that microservices imply a bounded context

doesn't actually think people are quitting microservices as much as the zeitgeist suggests


> I think that microservices are the best solution to the problem of scaling of development activities. 
> ==They allow a small, decoupled, autonomous teams to make progress independently of one another.==
> that's what they're for really and that's the reason that Amazon, Netflix, Spotify and many, many others built their business on that approach.

often a poor choice for small teams due to the overhead

- See orig definiton by James Lewis and Martin Fowler on martin fowlers site

If cannot deploy service, without testing against other services, then it isn't a microservice.

> [!cite] graphic at ~ 7:00 mark
> Microservices are:
> 
> - ﻿﻿Small
> - ﻿﻿Focused on One Task
> - ﻿﻿Aligned with Bounded Context
> - ﻿﻿Owned by Autonomous Teams
> - ﻿﻿Independently Deployable
> - Loosely Coupled

Must keep cost-benefit in mind

Costs
- network calls
- translation
- repo split overhead

> [!quote] graphic at ~ 10:47 mark
> ## Microservices Demand:
> 
> ### Sophistication in Development Approach
> 
> - ﻿﻿Autonomous Teams
> - ﻿﻿Organisational & Technical De-coupling
> 
> ### Sophistication in Design
> 
> - ﻿﻿Easy to Change
> - ﻿﻿Modular Systems
> - ﻿﻿Abstracted Conversations
> - ﻿﻿Well Tested/Verified...
> - ﻿﻿CD
> - ﻿﻿Trunk Based Development
> - ﻿﻿TDD
> - ﻿﻿Cl as Foundations!
> - ﻿﻿Contract Testing
> - ﻿﻿Ports & Adapters between Services

> [!quote] 15:23 mark
> The communcation between the pieces is more important than the pieces themselves.

## Related

- [[No Silver Bullet]]

