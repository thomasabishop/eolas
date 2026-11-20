---
tags:
  - LXC
created: 23/04/2026 17:21
updated: 2026-04-23T17:26
---
An LXC is not a Linux container in the sense of cgroups etc. It is a [User_Space](User_Space.md) interface for accessing the containment features that are native to the Linux kernel. 

Similarly to #docker, an LXC container is as close as possible to a VM without running a separate kernel and simulating hardware.