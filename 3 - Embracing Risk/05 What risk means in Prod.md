
### Traditional Risk
---
Most teams believe Risk  = doing something risky, which means deploying less frequent, freezing changes, avoiding experimentation and adding approvals
According to google this increases the risk, as it says
	Not changing itself is a risk

### Google's Definition
---
In SRE, risk is not
	Something might break
but risk is
> The probability of impact of user visible harm over time.

Risk comes from two sources: Change Risk and Stagnation Risk

1. Change Risk
	- Deploys, config changes and experiments
2. Stagnation Risk
	- Unfixed bugs, growing technical debt, outdated dependencies, slow recovery mechanisms
Most organizations only see the first one, but second one is equally a risk.

### Why Stagnation is often a bigger risk?
---
- Teams that avoid change accumulate fragility
- Small issues pile up, knowledge decays and systems drift from reality
- When failures happen, it's catastrophic
This is why
> Risk cannot be eliminated - only shifted in time

### Risk is always being spent
---
- If you deploy, you spend change risk
- If you don't deploy, you spend stagnation risk
There is no zero risk status. 
The only choice is:
> are we spending risk intentionally or accidentally?


