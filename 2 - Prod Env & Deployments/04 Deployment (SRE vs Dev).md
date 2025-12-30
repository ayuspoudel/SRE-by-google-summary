
> Traditional ops thinks stability comes from not changing things, but according to google stability comes from constantly changing, but safely.

## The core assumption 
---
Google treats **change as the default state**.
Not
- “Deploy when necessary”
- “Deploy carefully”
- “Deploy during windows”
But:
> **Production is always changing.**

### Infrequent Deployments are Dangerous
---
- Changes pile up
- Risk per deploy increases
- Rollbacks are harder
- Failures are larger
- Engineers fear production

### How to deploy?
---
- Small changes
- Frequent changes
- automated rollout and rollback
Frequent deploys mean:
- Less change per deploy
- Faster feedback
- Bugs caught earlier
- Confidence stays high
Teams that deploy often:
- Trust their systems more
- React faster
- Panic less

### Automation is Mandatory
---
At google scale with constant deployments automation is necessary for automated rollout, rollbacks, testing and health checks
If a human is approving every deploy, the system cannot scale.

### Faster rollback is important than rollout
---
> Google cares more about how fast you can rollback from a bad deploy

Since failures are inevitable, detection is imperfect, recovery speed defines outage size; rollouts and rollbacks must be automatic. In fact, rollbacks need to be fast. 


### SRE vs Devs - Who owns Deployment?
---
##### If Developers own everything?
- Developers deploy, get paged, firefight and reliability becomes secondary to features
- Result: Burnout, fragile systems, hero culture
- FAILURE
##### Ops Own Production
- Ops run systems, developers ship code. Ops absorb pain and developers optimize for speed
- Result: Slow change, high toil and constant tension
- FAILURE
##### Google's Model
- Developers own feature dev, business logic, correctness, service-level design, responding to bugs in code
- Developers are not absolved of production responsibility, but they are not expected to be reliability experts. They build the *what*.
- SRE's own 
	- SLO definition and enforcement
	- Error budget policy
	- Deployment safety
	- Capacity planning
	- Eliminating toil
	- Keeping humans out of critical path
- SRE's build the *how* safely

> SRE is a shared responsibility model, not a support role.

### Handoff model - Who takes ownership?
---
If a service meets reliability requirements, has defined SLOs, can be operated using automation, and will not generate excessive toil, then only it can be handed off to SREs. Else, its ownership can be returned to devs

