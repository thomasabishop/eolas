---
tags:
  - podman
created: 23/04/2026 17:31
updated: 2026-04-23T17:53
---
Podman quadlets are designed for orchestrating a multi-service architecture, similar in purpose to [Docker_Compose](Docker_Compose.md). 

Whilst you can shoehorn Docker Compose files into Podman, it is better to use quadlets. 

When using quadlets, Podman abstract the systemd service creation process, managing this on your behalf. 

A quadlet is just a systemd unit file with Podman-specific extensions that `systemd generator` converts into real systemd units at boot time. 

These are the main quadlet file types:

- `.container`
	- defines the main image that you will use in the container, e.g. `mariadb`
- `.volume`
	- defines named persistent volumes
- `.network`
	- defines a network for interaction between containers
	- only necessary if you don't want to use the default bridge network that Podman creates
- `.pod`
	- defines a group of containers that share a network namespace

These files are put in user-level directories or system directories (depending on their intended scope). `systemd-generator` creates the systemd equivalents in the standard systemd directories.

**Rootless example**:

```
./config/containers/systemd/mariadb.container
```

generates

```
.config/systemd/user/mariadb.service
```

Which you would start with:

```
systemctl --user start mariadb
```

The generator runs at every boot as the services only exist in memory, or when you run the standard `systemctl --user daemon-reload`.


## More on networks

The containerised Podman network can access the public internet by default. This, though, is a virtual network. So if you were running Podman within an [LXC](Linux_containers_(LXC).md) you would effectively have a virtual network within a virtual network. And as a result, ports would have to bubble up and you need to establish port-forwarding at two levels.

This is something you can manage via [Proxmox LXC settings](Proxmox_basics.md) or, you use `Network=host` in the `.container` settings which will default to the parent LXC network.
