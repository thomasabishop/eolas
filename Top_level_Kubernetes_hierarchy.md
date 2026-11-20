---
tags:
  - kubernetes
  - devops
created: 12/05/2026 12:34
updated: 2026-05-12T12:59
---
![](img/k8-hierarchy.png)

- The Cluster is known as the control plane. It manages nodes. 
- Nodes can be physical or virtual machines
	- Nodes will be one of two types - **control plane nodes** which run the K8s management software or **worker nodes** which run actual application workloads
- Pods run containerised applications