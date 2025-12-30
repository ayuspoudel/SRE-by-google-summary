> Black box monitoring tells you whether users are suffering
> White box monitoring tells you why

### Problem
---
Most teams monitor how system feels internally, but users only care about what they can do externally. Even if dashboards look fine, incidents would happen and alerts would fire late or not get fired and users were already angry.

### Black Box Monitoring
---
Black box monitoring is user centric and treats a system as opaque. It does not measure pod count, CPU, memory/ disk health but only measures:
- Latency
- Request success and correctness
- User journeys
- Error budget burn rate
- External probe success
All SLI Grade signals

Paging should always happen on Black Box signals only. 

Without black box:
- internal metrics look fine
- dependencies fail silently
- correctness bug slip through
- users experience failure before you notice

### White Box Monitoring
---
White box monitoring exposes internal state. It assumes you know how the system works, metrics are only meaningful in context

This is where all of the below are monitored:
- CPU
- Memory
- Disk
- Thread Pools
- Queue depth
- Pod count
- GC Pauses
The metrics are here to show causes not impact

White box monitoring is used to answer questions, debugging, diagnosis, capacity planning and postmortems. It can answer questions like:
1. Why is latency high
2. Which dependency is low
3. Where is saturation happening
4. What should we scale or fix

