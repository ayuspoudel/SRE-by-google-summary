> Service Level Indicators
> **SLI answers: “Did this user interaction succeed?”**  
   **SLO answers: “How often are we allowed to fail?”**

### Mental Model
---

| Layer # | Layer Name                        | Meaning                                                                                            |
| ------- | --------------------------------- | -------------------------------------------------------------------------------------------------- |
| Layer 1 | Reality                           | What actually happened<br>- Individual user requests<br>- Each one either succeeded or failed      |
| Layer 2 | Measurement (SLI)                 | Count good vs total over some window<br>- *What fraction of user actions succeeded recently*       |
| Layer 3 | Expectation (SLO)                 | We promise X% users success over Y time<br>*This is a policy not observation*                      |
| Layer 4 | Control (Error Budget, Burn Rate) | Compare measurement SLI to SLO and decide whether to allow risk<br>*This is decision making layer* |

SLI is not just counterpart of error rate, but it is a measurement of how many good requests were completed, how slow it was, what is an incorrect response. 
No system should assume *We already know what failure is* 
In real system that assumption is false unless the below are answered:
	- Is 900ms response a failure?
	- Is a 2xx with wrong data a success?
	- Is a timeout caused by client a failure?
	- Is a partial response acceptable?
> SLI is complementary of error rate but with context

### What makes a good SLI?
---
After teams accept that SLOs must represent user experience, the next failure mode appears:
- Teams should choose almost-right SLIs
	- Which sound reasonable
	- Which are measurable
	- Which feel technical'
> SLO failures come from bad SLIs not bad math

An SLI must directly measure if user's request succeeded or not. Not whether the system was healthy, infrastructure looked fine or service was up.

##### The Four Golden Signals
| Signal     | Feature                 | SLO | SLI |
| ---------- | ----------------------- | --- | --- |
| Latency    | was it fast enough?     | Y   | Y   |
| Errors     | did it succeed?         | Y   | Y   |
| Traffic    | how much demand exists? |     | Y   |
| Saturation | are we close to limits? |     | Y   |
Only latency and errors belong in SLOs, traffic and saturation are explanatory not contractual
##### What constitutes a good SLI?
1. It should be binary at user level
		For each user request it should be success or failure, fast or slow. Not averages, trends or percentiles. 
2. User Visible
		If it degrades and users do not complain it is not a SLI. 
		Examples of good SLIs:
			- HTTP request returns correct response
			- Checkout completed successfully
			- API returned 2xx within 1s
			- File upload finished and persisted
3. Directly attributable to the service
		The service must own the metric, be able to improve it, be responsible for its failures. 
		If failures are due to downstream systems you do not control, client behavior and external networks, then you must account for that explicitly, or you punish the wrong team.
4. Cheap and reliable to measure
		SLIs must be easy to compute, hard to fake, not depend upon fragile principles
		If SLI breaks during an outage, its useless. It should be countable even during outage.
		SLIs must be derived from:
			- request logs
			- server-side metrics
			- well-defined events

**What disqualifies as an SLI?**
-> CPU, memory, disk, pod restarts, node availability
These are causes not outcomes

##### How to decide an SLI
###### Identify a user viable action
- What did user try to do?
	- Load page, submit checkout, fetch API data, upload file or send a message
	- It its not a user action its not a SLI candidate
###### Define what success means?
- Success should match user expectation
	- For a checkout service a user request is successful if
		- HTTP status is 2xx **&&**
		- Latency < 1s **&&**
		- Order is persisted
	- The definition must be binary, unambiguous and defensible
	- No averages, or no mostly works
###### Measure at event level
- A system should be instrumented such that every single event can be classified
	- For each request (*was it good or bad?*)
	- It comes from (*logs, counters, histograms*)
###### Aggregate into an SLI

> SLI (Service Level Indicator) = good_events / total_events

- Example:
	- 1,000,000 checkout requests
	- 999,500 meet success definition
	- SLI = 99.95%
- The number has no meaning by itself yet but is just a measurement.

### SLI is more granular
---
- SLI operates per request
- SLO operates per time window
- Error Budget operates per service

| Metric       | Feature                                   |
| ------------ | ----------------------------------------- |
| SLI          | microscope (truth at event level)         |
| SLO          | contract (acceptable aggregate behavior)  |
| Error Budget | control knob (how much risk can be spent) |


### SLI is product design, not monitoring
---
For design a good SLI it must be known that
- What do users care about?
- What failures are acceptable?
- What latency is too slow?
- What correctness matters?
This is why google treats SLI as product design, not a monitoring task.


