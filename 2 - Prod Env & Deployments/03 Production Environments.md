### What is production?
---
Production is not only where code runs, but production is:
- constantly changing
- failure prone
- shared environment
that must be engineered first-class

	How do you run a system that is continuously changing and failing at the same       time?

### Ways to think at Google
---
- Servers are disposable should not be treated as pets
- Human interventions should not be made, but systems should be adaptable
- Failures are not exceptional but are expected


### How google runs its production systems?
---
- Homogeneity at massive scale:
	- Runs huge identical or similar machines at large scale
	- Very similar hardware, OS and config
	- This ensures easy automation, predictability, fewer special cases
- Machines are replaceable not precious
	- If a machine is failing, throwing errors it should not be shh-ed, debugged or nurse it back, but should be replaced (killed, replaced and moved on)
- Constant change is normal
	- Frequent deployments, change in configs, dynamic traffic are normal for google's production systems
	- Stability for them comes from safer changes, faster rollbacks, and automated enforcement
- Humans are not control plane
	- Humans design systems, set policies and analyze failures  
	- Humans should not decide per deploy safety, react to every failure, keep systems alive manually
	- Control plane should always be a software


## Mapping this to modern systems (important)
---
Some parallels can already be drawn

- Kubernetes assumes pods die
- Autoscalers assume churn
- GitOps assumes constant change
- Immutable infrastructure assumes replacement, not repair

These are descendants of Google’s production philosophy, not inventions of their own.