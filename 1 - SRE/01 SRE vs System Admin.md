## Why This Comparison Exists
---
Google introduces this comparison to explain why traditional operations models break at scale. The goal is not to criticize system administrators, but to show that human-driven reliability does not scale in modern, fast-changing systems.

## Traditional System Administrator Model
---
**Core characteristics**
- Operations is primarily manual work
- Reliability depends on human experience and care
**Failure handling**
- Logging into systems, Debugging manually, Applying one-off fixes
**Where knowledge lives**
- People’s heads, Runbooks, Tribal knowledge
**How safety is enforced**
- Processes, Change approvals, Maintenance windows
**View of reliability**
- “Keep the system up”, Downtime = failure
**Where this model works**
- Small scale, Low change velocity

## SRE Model
---
**Core characteristics**
- Operations is treated as a software engineering problem

**View of reliability**
- Measured
- Quantified
- Managed through objectives

**Failure handling**
- Fix the incident
- Eliminate the root cause via automation

**Operational philosophy**
- Repeated manual work is toil and must be removed

**Where knowledge lives**
- Code
- Automation
- Metrics

**How safety is enforced**
- Automated guardrails
- Policies encoded in systems

**View of reliability**
- Probabilistic
- Balanced against change velocity

**Where this model is required**
- Large scale
- High change velocity

## Key Differences at a Glance
---
- System administrators scale people to systems
- SREs scale systems to remove people from the critical path
- System administrators rely on care and experience
- SREs rely on automation and metrics
- System administrators react to failures
- SREs design systems that expect and tolerate failure

## Why Google Chose SRE
---
Google needed reliability that:
- Does not depend on who is on call
- Does not slow down development
- Improves automatically over time

SRE exists to make reliability deterministic, enforceable, and engineerable.

## One-Line Mental Model
---
System Administration manages reliability with people.  
SRE manages reliability with software.
