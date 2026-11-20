---
tags:
created: 22/06/2026 11:55
updated: 2026-06-22T12:00
---
## Networking 

Generally speaking, the following are created in order to enable network access for an EC2 instance:

- An _Elastic Network Interface_ (ENI)
	- The cloud-based equivalent of a [Network_card](Network_card.md) on a physical device, that has a [MAC address](MAC_addresses.md) and serves as the physical interface between the computer and the public internet and local network 
- An _Elastic IP address_ (EIP)
	- A public IP address that is retained after instance terminations and restarts and which can be reassigned to other instances if one goes down 

Both of these are created automatically with defaults when you create an EC2 instance. In the case of the EIP you get a temporary IP however, that doesn't persist after restarts. This is what necessitates an EIP. With the ENI, your instance gets assigned the default `eth0` but it is more likely you will create an EIP independently, in order to do load balancing and re-assignment in the case of instance problems. 

