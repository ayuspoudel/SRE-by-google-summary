### Choosing SLO Window
---
##### Very long windows fail
- 1 year SLO window has several problems like
	- Severe outages barely register
	- Teams ignore budget burn
	- Users suffer while metrics look fine
	- No urgency signal
- Long windows hide pain and remove accountability
##### Short windows also fail
- 1 hour window turns SLOs into alerts, which is not their purpose
	- Single deployment can also violate SLO
	- Error budget is tiny
	- Teams become afraid to deploy
	- Automation crashes
##### For critical services google chooses 30 day window, for slower ones it is 60day


### Rolling windows are way to go
---
- Fixed windows can cause
	- End-of-period risk dumping
	- artificial freezes
	- misleading improvements
- Rolling windows ensure
	- Every moment matters
	- recent behavior dominates
	- recovery is gradual not instant
- Google insists rolling windows for honest SLOs
Example of rolling window:
	Customers of a food place do not ask
		How was food on January 1st?
		How was food last month?
	They ask
		How has food been recently
> A rolling window means at any point of time, we look back at a fixed amount of time from now and evaluate reliability over that period

That's it, no resets, no calendar boundaries and no new month.

**A concrete SRE example of rolling window**
Let's say window size = 30 days
At 10 AM today, reliability is evaluated from 10 AM today to 10am last month
At 10:05 AM today, reliability is evaluated from 10 AM today to 10:05 am last month
The window slides forward constantly, old data slowly falls out, new data slowly comes in, that is why it is called rolling.

Rolling window is good due to:
- no resets
- no safe dumping period
- Every failure that has a cost
- Cost fades naturally

It means:
> Look back from now, has the last 30 days been good enough?

**How error budget fits into this**
Error budget = How much failure is allowed inside that rolling window?
As time move forward:
- Old failures fall out of the window
- Budget recovers slowly
- trust rebuilds granularly
No instant forgiveness
No sudden reset

