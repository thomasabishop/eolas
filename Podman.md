---
tags:
  - podman
  - LXC
  - linux
created: 23/04/2026 17:26
updated: 2026-04-23T17:37
---
Podman manages native [Linux_containers_(LXC)](Linux_containers_(LXC).md) as #systemd services. 

One of the main advantages over #docker is that you are dealing with native Linux processes and have access to systemd and `journalctl` along with the standard Linux file system.

In contrast to Docker it is rootless. No processes run as root in contrast to the `dockerd` daemon which uses resources even when idle. 

There is no such thing as a "Podman image". Podman uses the same OCI-format (Open Container Initiative) images as Docker. (Really Docker images are OCI images but the brand name has stuck.) When you run `docker pull mariadb` and `podman pull mariadb`, you are pulling the same image (from the Docker registry).