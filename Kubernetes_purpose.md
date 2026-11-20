---
tags:
  - kubernetes
  - devops
created: 12/05/2026 12:26
updated: 2026-05-12T12:34
---
A platform for automating the deployment and management of [containerised](Containerization.md) applications at scale. 

Necessitated by the rise of the micro-services application architecture: lots of small services typically packaged as [Docker_containers](Docker_containers.md). 

Key benefits:

- scheduling
	- assign a container to a K8s node based on available resources
- self-healing
	- restart containers automatically, reschedule the work of a server that has died
- scaling
	- add or remove container instances based on traffic/CPU/memory load
- zero-downtime deployment
	- old servers can be replaced with new ones incrementally
- infrastructure-as-code

