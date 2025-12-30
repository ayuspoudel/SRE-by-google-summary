> Monitoring should answer if users are suffering right now, or if they will suffer soon; which then answers should SRE's act immediately?

### SRE Monitoring Principle
---
	Monitoring exists to tell you when to wake a human up
Not to:
- Collect data, draw pretty graphs, or justify architecture

##### Four Golden Signals:
1. Latency
2. Traffic
3. Errors
4. Saturation
These metrics clearly map user pain.
They are user centric, they apply to almost any systems, expose failure early and are hard to game.
	Notice, CPU, memory, pod count is not listed

**How it connects to SLOs and SLIs**
- SLIs are derived from error and latency
- Traffic contextualizes SLIs
- Saturation predicts future SLO violations
Thus, monitoring supports SLOs, it does not replace them

### SRE Alerting Principle
---
Monitoring and alerting are very different and strictly separate according to google.
Monitoring provides broad visibility, many metrics, dashboards and are used for investigation. While alerts should be extremely limited, tied to SLOs, wakes humans and must be actionable.

> Every alert must be actionable, urgent and tied to user impact

If an alert:
- does not require immediate action
- cannot be acted upon
- does not affect users
then it should not page anyone.
It should merely exist as a dashboard, log or report

CPU usage, memory usage, disk usage, queue depth create noise and do not map user pain. These also train engineers to ignore alerts.

**When should alerts be fired?**

| Incident                               | Alert             |
| -------------------------------------- | ----------------- |
| SLO violation is imminent or happening | Page Immediately  |
| SLO burn rate is high                  | Page or escalate  |
| Symptoms that predict SLO failure      | Ticket or Warning |
| Everything else                        | Dashboard only    |

### SLO