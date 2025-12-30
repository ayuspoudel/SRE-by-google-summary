
> *Error budgets turn reliability from a moral expectation into an engineering control system, allowing teams to move fast when it is safe, forcing them to slow down only when users are at risk, and removing humans, fear, and politics from reliability decisions*
### The Dangerous Misunderstanding
---
> SLO is the number we always want to meet

This mental model is catastrophically wrong. It turns SLOs into mere stress generators, vanity goals, fear triggers and weapons in postmortems.

### What an SLO actually is
---
In Google's model, an SLO is
	A mutually agreed contract between the service owner and its users about acceptable reality.
Not a promise of perfection. 
It is a boundary of acceptability.

From SLO users get:
- A clear expectation of reliability
- Protection from unacceptable pain
- Predictable behavior
What engineers seek:
- Freedom to move task
- Permission to take risk
- Protection from blame when failures stay within bounds
This is why SLOs are empowering, not restrictive

Since, SLO is a contract:
- Meeting it perfectly is not required
- Violating it occasionally is acceptable
- Exceeding it does not earn extra credit


### Incidents based on SLOs
---
- An incident within SLO
	- acceptable cost of doing business
- An incident that threatens SLO
	- Requires action
- An incident after SLO is violated
	- demands prioritization of reliability


### Error budget
---
> How do we operationalize SLO contract without meeting, fear or humans arguing

Error budgets exist to answer that question. They are not a metric, not dashboard, they are a control mechanism.

##### The core idea
A error budget is simply:
> The amount of unreliability you are allowed to have, given your SLO

If your SLO says:
- 99.95% success over 30 days.
	- 0.05% of failure is accepted over a 30 days window
That 0.05% is the error budget

Error budget answers question like:
	Are we still allowed to take risk right now?

It protects users because excessive failure is capped and because reliability work becomes mandatory when budget is gone.

##### How are error budget calculated and interpreted
> SLO: 99.95% success over a rolling 30 days
> Allowed failure: 0.05%
> Time Window: 30 days
> Requests/Day: 1,000,000
> 30 days: 30,000,000
> Allowed failure: 0.05% of 30,000,000 = 15000 failed requests per month
> That is the entire error budget

Once this is framed it becomes plausible or it is established that
- Some failures are accepted
- The question is only about how fast they are happening.


### Burn Rate
---
Burn rate answers
> How fast are we spending the error budget compared to how fast time is passing?
> 	 burn_rate = actual_error_rate/ allowed_error_rate


- Burn rate = 1
	- Spending budget evenly across the window
- Burn rate > 1 
	- Spending budget too fast
- Burn rate < 1
	- Budget is healthy, velocity can be increased

Burn rate is needed because it gives an idea of how fast the error budget is being spent

##### Multiple burn rates (Short vs Long)
Google often uses two windows:
- Short Window (5 minutes)
	- Detect Fast Failure
- Long Window (1 hour or 6 hours)
	- Confirm Sustained failure

##### Time to exhaust
Time to exhaust is the time it will take at current burn rate to spend the entire error budget
> time_to_exhaust = SLO_Window / burn_rate

##### Multiple burn rates example

Say a company does a deployment:
	At 5 minutes the number of errors user faced are 5000, for 50000 requests
	This means the error rate is 10%
	Say, their allowed error rate is 0.1%
	So burn_rate_5m = 10% / 0.1% = 100
	Now time_to_exhaust = 30/100 = 7 hours
	This means at current rate the error budget will be spent within 7 hours, which is fatal
	**This requires immediate action**

Another Scenario (silent, slow degradation):
	Say in 5 minutes time, over a 6h window 75-120 requests are failing for 50000 reqs
	This means per 5m window error rate is  0.24%
	burn_rate_5m = 0.24 / 0.1 = 2.4
	Time to exhaust = 30/2.4 =~ 14 days
	This is not alarming, yet.
	**But this can be alarming in a sustained 6h window**
	Say 10000 req failed over past 6h window for total 3,600,000 requests
	Error Rate over 6h = 0.27%
	burn_rate_6h = 0.27 / 0.1 = 2.7%
	Budget exhaustion time = 30 / 2.7 =~10 days
	**This is alarming now, because this is a sustained degradation**

Therefore
> 5 mins budget is not safety
> 6 hours budget is not slowness
> Together they are correct





