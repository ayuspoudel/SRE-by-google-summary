> Overly aggressive SLOs quietly destroy systems
> An SLO target is chosen by analyzing how a specific SLI correlates with user pain and then setting the lowest acceptable boundary.

### The Problem
---
Teams choose very high SLOs which causes
- Constant error budget exhaustion
- Frequent deploy freezes
- Fear of Change
- Slow recovery
- Burnout
- Engineers gaming metrics
At worst part:
- Users do not even notice the difference
> Reliability above user need is waste

### Core SRE Principle
---
> SLOs should be set based on user expectation

We should not ask
	How reliable can we make it?
But we should ask
	At what point do users feel pain

### Higher SLOs are expensive
---
Each additional nine costs exponentially more:
- Better redundancy
- More capacity
- More complexity
- Slow deploys
- Slow velocity (remember reliability and velocity tradeoffs)

### How to choose SLO
---
##### Start with history of SLIs
- Look at past reliability, incident frequency, user complaints and support tickets
- If a service historically runs at 99.7% SLI, a 99.99% SLO is a fantasy
##### Correlate SLI drops to user pain (inflection point)
- When did users complain, revenues drop and trust degrade?
- This is called the **inflection point**
- Below inflection point users care, above that users don't care
- This inflection point is SLO target
##### Choose the lowest acceptable SLO
- It will maximize error budget, maximize innovation and minimize operational drag
##### Validate with stakeholders
- SLOs are business decisions, product decisions, trust decisions. Engineering provides data, but product decides the tradeoff

### A concrete example
---
> Checkout API

Observed data

| Incident                 | Success Rate     |
| ------------------------ | ---------------- |
| Users complain           | <99.9%           |
| No complains             | >99.9 && <99.99% |
| Infrastructure struggles | >99.95%          |

Decision:
99.9% is too risky
99.99% is too expensive
99.95% is chosen

Not because it’s “nice”, but because:
- It matches user tolerance
- It leaves error budget
- It allows frequent deploys


### One service can have multiple SLOs
---
Read API can have 99.99%, write API can have 99.9% and admin operation can have 99%
It is because user toleration differs, cost differs and blast radius differs

> SLO should be used to buy velocity intentionally


