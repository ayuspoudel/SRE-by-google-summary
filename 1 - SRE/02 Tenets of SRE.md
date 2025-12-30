### Tenet 1: Embrace Risk
---
SRE does not try to eliminate risk, but try to understand, measure and spend risk deliberately.
Risk is unavoidable, trying to eliminate all risks leads to frozen systems, fear driven decision making, large, catastrophic failures when change finally happen.

	SREs ask how much failure is acceptable and where?

This is the philosophical root of Error Budgets, Canary Deployments, Progressive Rollouts, Deployment Blockers.

### Tenet 2: SLO as primary metric
---
SRE's should reject, "uptime looks good", "no one complained", and "system feels stable. " These are subjective and dangerous at scale. SRE's should define what users care about, then measure only that. 
SRE's should not measure CPU, Memory and Pod Count
SRE's should measure only Successful Requests, Latency Thresholds, Correct Responses.

	SLOs turn reliability from opinion to a contract

SLOs ignore internal system health, resource utilization and infrastructure elegance. It focuses on correctness, availability and latency.

What is SLO?
- A defined metric such that 99.9% of requests must succeed over a 30 day window.
- Out of every 1000 req. 999 must succeed, 1 is allowed to fail.
How to define SLO?
- Step 1: Identify critical user journey (not micro-service)
	- Name what user will do with your service in one sentence (load dashboard, submit payment....)
- Step 2: Define what success means for that action
	- Success must be binary yes/no. Like http responses, response<300ms and so on
- Step 3: Choose the failure modes users actually notice
	- What kinds of failure would make users complain, churn or lose trust? (request errors, slow responses, timeouts and so on)
	- SLOs measure visible pain, not internal drama
- Step 4: Look at historical data
	- When did users complain, when did tickets spike, when did revenue drop, when did pages started coming in? Then they correlate error, latency and availability.
- Step 5: Pick a target that balances trust and velocity
	- How unreliable can we be before users loose confidence. Teams should not deliberately choose maximum possible reliability. Why?
		- Higher reliability cost more, slows change and increases complexity.
	- Internal tool: 90%, User Facing: 99.9%, Payments 99.99%.
	- Critical systems have higher SLOs.
- Step 6: Define Time Window
	- Real teams choose 30 days (common), 28 days or 7 days (for fast moving system)
	- Long windows prevent overreaction to noise, allow controlled risk taking and enable error budgets to exist.
- Step 7: Validate SLOs against Reality
	- Would this SLO have blocked deploys during known bad weeks?
	- Would it have allowed deploys during healthy periods?
	- Does it match how on call felt during incidents?

An Example of setting SLO by a checkout-api team:
	A checkout team starts by identifying “placing an order” as the critical user action, defines success as an HTTP 2xx response with a correctly created order in under one second, and measures the success rate over time; then, instead of guessing a target, they look back over several months and correlate success-rate drops with real impact signals such as pager storms, support ticket spikes, and revenue dips, noticing that brief drops to around 99.93% cause no user pain, sustained drops near 99.9% lead to minor complaints, and drops below roughly 99.85% consistently trigger angry users and measurable business loss; based on this observed pattern, they deliberately choose 99.95% as the SLO because it represents the last safe zone before serious pain begins, rejecting stricter targets like 99.99% as unnecessarily slowing deployments and looser ones like 99.9% as allowing too much user harm, apply this target over a 30-day rolling window to tolerate short blips while catching sustained degradation, agree that falling below it means stopping risky deploys and focusing on reliability, and finally wire that rule into automation so the system—not humans—enforces the boundary between acceptable risk and unacceptable user impact.

### Tenet 3: Eliminate Toil
---
Most operational pain is not caused by failures, but caused by repetitive human work.
Systems don't just fail, but they fail in the same ways, over and over, requiring humans to do the same fixes, over and over. 
Toil is work that is:
- Manual
- Repetitive
- Automatable
- Operational
- Produces no long-term value
These are classic toil patterns:
- Restarting services after known failures
- Manually scaling replicas
- Applying the same config change repeatedly
- Following the same runbook every incident
- Manually approving deploys “just in case”
- Investigating alerts that never lead to fixes

	According to google SRE's should spend at the most 50% of their time on toil. 
	Else, systems would stagnate, automation work would never happen, reliability decays over time and teams burn out.


### Tenet 4: Automation Over Human Intervention
---
Tenet 3 alone is not enough. Eliminating toil tells you what is wrong, but automation tells you how reliability is enforced. Google learned that even after identifying toil, teams make a fatal mistake, they leave humans in critical path of reliability. This tenet explains why that is unacceptable at scale. 
Automation is for safety:
- Automatic rollback when error budget burn spike
- Deployment blocked when SLO is violated    
- Circuit breakers instead of manual restarts
- Canary analysis instead of “looks good to me”


### Tenet 5: Measure what matters
---
More metrics do not create more reliability, but they make system less reliable by distracting engineers and encouraging wrong behavior. The purpose of this tenet is to answer:
	What should we pay attention to, and what should we deliberately ignore?
In simple words, google realized that
	If a metric does not drive a decision, it is a liability
Therefore, SRE says:
	Measure only what reflects user experience. 

Metrics that satisfy the three conditions are only important:
- User visible behavior
- Correlate with real pain
- Trigger a clear response

CPU, Memory, Disk Usage, pod count, thread count, queue depth and so on are useful for debugging but useless for deciding safety and site reliability.

Google elevates only small set of signals:
- Request Success vs Failures
- Latency relative to user experience
- Correctness of responses
- Availability of user journey

Without tenet 5, teams do things like stop deploys because CPU is high, roll back because memory spiked, panic over noisy alerts and so on. But with this tenet:
- If SLOs are met, nothing else matters
- If SLOs are violated, everything else is important

### Tenet 6:  Reliability is a feature - Not a goal
---
Google adds this tenet because teams naturally drift towards a dangerous instinct that more reliable is always better. At small scale it might be true, but at large scale it is dangerous.
This tenet exists to prevent SRE from becoming
- Anti-change
- Fear Driven
- Velocity hostile
- Innovation Killing
SREs does not aim to maximize reliability. SRE aims to right size reliability. Which is:
- Enough reliability to earn user trust
- Not so much reliability that changes become impossible
	Every system has a failure budget whether you accept it or not

Once it has been accepted that reliability is a feature
- It has to be budgeted
- It has to be spent intentionally
- Teams have to stop spending when its gone

With this tenet:
- Teams deploy aggressively when healthy
- Teams slow down only when necessary
- Reliability work is prioritized when it matters
- Engineers stop arguing about "being careful"

