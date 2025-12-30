### Common mistakes teams make 
---
- One SLO per service “for simplicity”
- Combining availability and latency
- Ignoring correctness entirely
- Treating all SLO violations as equal
- Freezing all deploys when one SLO burns
These mistakes recreate traditional ops under a new name.

### Canonical Dimensions of Reliability
---
1. Availability SLI
		Did the request succeed at all? 
		Ex: HTTP 2xx vs non 2xx, RPC success vs failures. 
		Can users use this service?
2. Latency SLI
		Did the request complete fast enough?
		Does the service feel responsive?
3. Correctness SLI
		Did the service return right result?
		Ex: Invariant checks, validation passes, semantic correctness flags
		Its call about can the users trust the service.

**Why to separate SLIs?**
Because they fail independently.
Ex:
- Database corruption -> Correctness failures, availability OK
- Cold Starts -> Latency failure, correctness OK
- Throttling -> Availability failure, latency irrelevant
If one single SLI is considered:
- Diagnostic power is lost
- Real user pain is hidden
- Engineering effort is misallocated

### Composite SLO
---
Composite SLO is not averaging SLIs, multiplying percentages, inventing a single magic number. But instead it is:
> Multiple independent SLOs that must be each respected.

Ex:
- Availability SLO = 99.95%
- Latency SLO = 99% for less than 1 second
- Correctness SLO = 99.99%

Each has its own error budget, burn rate and failure modes, since each has its own SLI.

### How error budgets work with composite SLOs?
---
Each SLO has its own budget. If availability budget is exhausted, latency budget is still healthy. This means, deploys that affect availability -> blocked, but ones that improve latency are still fine.
This allows selective risk-taking, rather than blanket freezes.

### How to use in practice?
| Dimension        | Governs                                                        |
| ---------------- | -------------------------------------------------------------- |
| Availability SLO | - Infra changes<br>- Dependency Upgrades<br>- Scaling Work     |
| Latency SLO      | - Query plans<br>- Caching<br>- Code paths                     |
| Correctness SLO  | - Schema Changes<br>- Migrations<br>- Business logic refactors |


