> **Toil is reliability debt paid with human attention.**
> And human attention is the scarcest resource in production.

> Systems till consume human time in ways that do not scale

This chapter exists to explain:
- What kind of work destroys reliability over time?
- Why throwing more people at ops fails?
- Why SRE treats some work as a bug, not a duty

### Problem
---
At scale, a pattern recurs frequently
- Services become more complex
- Reliability requirements increased
- Human operational work increased
- Teams hired more operators
- Reliability is still degraded

> Human effort does not scale linearly with system complexity

Toil is a mechanism by which system slowly kill themselves

### What is toil?
---
Toil is a work that is:
1. Manual
2. Repetitive
3. Automat-able
4. Reactive
5. Does not create long term value
All five must be true for something to become a toil

Ex:
- Manually restarting crashed jobs
- Re-running failed pipelines by hand
- Cleaning up disk space repeatedly
- Responding to same alert every week
- Manually approving routine deploys
- Copy pasting run-book steps during incidents
These are system failures

**What is not toil?**
- Designing automation
- Writing run-books
- Debugging a novel incident
- Doing postmortems
- Improving instrumentation
- Making architectural reliability improvements
These create a future leverage, toil does not.

> If a task is important to be done repeatedly, it is important enough to be automated

Toil causes:
- Human error
- Inconsistent responses
- Slower incident recovery
- Knowledge silos
- Alert fatigue
- Deployment fear

### The 50% rule
---
Google sets a hard rule:

> **SREs should spend at most 50% of their time on toil.**

If toil exceeds this:
- SRE engagement is reduced
- reliability work is prioritized
- product velocity is slowed
- automation becomes mandatory
This rule protects:
- humans
- systems
- the SRE model itself
Without this:
- SREs become human cron jobs
- Automation never happens
- Reliability stagnates
- SRE becomes ops with a new title
> Do you want features, or do you want humans doing robot work?

