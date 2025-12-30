
### False Extremes
---
##### 1. Reliability above all else
- Deploys slow down, approvals will multiply, fear dominate decisions, changes pile up
- Result: Fragile systems, rare but catastrophic failures, innovation stalls

##### 2. Velocity over all else
- Ship everything, no guardrails, failures are frequent, users lose trust
- Result: Churn, reputation damage, reactive firefighting
- This feels fast, but its not sustainable

### Reliability and Velocity are in tension
---
1. Maximum reliability is never the goal
2. A system which is too reliable has below problems:
	1. Changes are scary, engineers fear production, bugs linger longer, recovery paths rot, failures grow in size.
3. Velocity is a reliability requirement. Faster iteration enables:
	1. Smaller changes, faster fixes, continuous learning, healthier systems.
	2. Teams that cannot move fast accumulate technical depth, lose operational clarity and fail more spectacularly


### How reliable should we be?
---
***SLO*** - It is not a reliability goal, but a boundary
It says:
	If Above SLO, move fast. I.e greater velocity
	If below SLO, slow down. I.e lesser velocity

Without SLO:
- Teams argue
- Decisions vary by person
- Fear Wins

With SLO:
- Decisions are mechanical
- Blame disappears
- Velocity becomes safe

## Why this must be a business decision
---
Google is explicit:
> **The reliability–velocity tradeoff is not an engineering preference.**

It encodes:
- User tolerance
- Market expectations
- Revenue impact
- Trust boundaries
Engineering supplies data.  
The business chooses the boundary.
This protects engineers from being blamed for “too many deploys” or “too many failures.”