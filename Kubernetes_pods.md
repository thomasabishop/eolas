---
tags:
  - kubernetes
  - devops
created: 12/05/2026 12:59
updated: 2026-05-12T13:09
---
Pods comprise one or more containers that share a network and storage context. As such they are like a small virtual computer on a given node. 

Pods are defined in Pod spec files (written in YML).

A pod specification is a _desired_ state as opposed to an instruction to a specific machine (in contrast to, say, [Docker_Compose](Docker_Compose.md)). A pod is designed to be **agnostic towards** and **interchangeable across** the specific machine it is run on. Consequently, pods can be moved across different nodes as necessary which is an essential part of K8s scheduling.

Note that although pods are like little virtual computers, you do not manage their RAM/CPU etc. This is specified at the node level. They are more like a lightweight, logical wrapper within a node. 

Variables for interchangeability 
Example podspec 

