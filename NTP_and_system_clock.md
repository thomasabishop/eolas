---
tags:
  - time
created: 01/09/2026 20:00
updated: 2026-09-01T20:06
---
The system clock is the RTC (real time clock). This has its own battery. Does it persist in between boots?

For most time-based tasks at runtime, programs rely on a software clock that exists in memory. This regularly checks with remote NTP (Network Time Protocol) servers to resync itself and reduce drift. 

Drift is a loss of accuracy from the NTP time, either too fast or too slow. To abruptly reset the software clock could cause problems for software currently running so, if there is drift, it is normalised slowly, not all at once. This process is called _slewing_. 