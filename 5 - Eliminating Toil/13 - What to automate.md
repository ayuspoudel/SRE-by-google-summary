### Problem with Automation
---
- Automation is not free
- Automation of rarely used pipeline can slow teams, decrease reliability
- Too much automation can built fragile automation
- Teams spend more time maintaining automation rather than doing the work manually

### Toil must be worth automating
---
- Toil should be eliminated when cost of automation is lower than the long term cost of doing the work manually
  This is a engineering tradeoff, not a moral one

### Axes of decision to automate
---
1. Frequency
	If the task happens daily, its good to automate. If once a year, does not need to be automated.
2. Human error risk
	If mistakes are costly, automate early. If not, priority of automation is low.
3. Cognitive load
	If a task requires deep context, it should be automated. It breaks knowledge silos. Else, if it can be done safely from a checklist, maybe tolerate.
4. Stability of the task
	If the task is stable, repeatable, it is good to automate. Else, automation will rot.

> Automating wrong thing can increase toil

### The SRE Question on Automation
---
An SRE should not ask:
	Should we automate this?
An SRE should ask:
	Should this be automated now?

Automation should increase the velocity of team's iterations, else its of no use.

