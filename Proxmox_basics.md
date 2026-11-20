---
tags:
  - proxmox
  - servers
  - homelab
created: 07/04/2026 18:26
updated: 2026-04-07T19:00
---
Proxmox is a type of hypervisor that runs on the bare metal of a machine. You install it in the manner of an OS on a number of physical machines and then join them together into a cluster. Once you have created the cluster, you are provided with a single, unified web UI (on any one of these nodes) that shows and manages all nodes together.

Crucially there isn't a concept of _first amongst equals_ or 'master' node when it comes to the different nodes. Within Proxmox the different nodes form a "quorum".

To run services on the nodes, you install either a VM or more lightweight native Linux containers (LXC), managed via the web UI. 

LXC containers are more like mini virtual machines than Docker containers, they operate using #systemd and have their own network stack and file system. As a result of using systemd they can run multiple processes like an actual OS. This is another advance on Docker where to run multiple processes you must use multiple images orchestrated via a Compose file. 

The typical operational hierarchy would be to use Podman within an LXC at the application layer for installing and running third-party applications (in the manner of Docker). Multiple #podman images can run in the same LXC but more effectively than Docker since Podman integrates more seamlessly with systemd and doesn't require root permissions. 

For more advanced applications it would be advisable to use Podman quadlets limited to a single LXC.

For applications that demand more resources the convention is to use a full VM rather than an LXC. 

Proxmox allows you to manually modify workload distribution across nodes, it doesn't automatically do this (in contrast to say, Kubernetes). You can create snapshots of resources and then move them around your nodes or migrate to a more powerful node.

