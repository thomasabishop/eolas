---
tags:
  - encryption
  - VPN
created: 21/04/2026 16:30
updated: 2026-04-21T17:45
---
Like all [VPNs](How_tunneling_works_with_VPNs.md), Wireguard works by creating a virtual network that can be used over the public internet to access devices on a local, private network, as if they are directly on the local network. 

Every peer (member of the virtual network) has a public and private key pair. In fact, these key pairs are generated first and then, as a secondary step, _applied_ to given (virtual) [IP](IP_addresses.md). 

Each peer on the Wireguard network has a config file that looks like this:

```
[Interface] 
	PrivateKey = aB3kL9mNpQvR2wXjH7tYdF4sCeE6uZiGnDoWhW8eM1q= 
	Address = 10.0.0.2/24 
	DNS = 1.1.1.1

[peer]
	PublicKey = 7x8K2mNpQvL9wRjH3tYdF6sBcE4uZiGnAoXhW1eM0q
	Endpoint = 119.32.45.67:51820
	AllowedIPs = 10.0.0.1/32, 10.0.0.3/32
```


`Interface` designates the properties of the peer itself, most importantly, it's private key and its address on the virtual network (119.32.45.67:51820).

`peer` is the machines it can connect to. In this particular example, the config designates that the peer 10.0.0.2/24 can connect to _two_ other peers on the virtual network:
- 10.0.0.1/32
- 10.0.0.3/32 

Say you are away from home and using the 10.0.0.2/24 peer as your machine. You  wish to connect to or share data with a device that only exists on your local network, with no public internet address. You can do so, providing this peer is in your `peer` array.

You send your request to the the virtual IP of the local machine you want to connect with, e.g. 10.0.0.1. This IP only exists on the virtual network, not on the public network. In fact it is hidden from the public internet. 

The Wireguard network interface on your client (10.0.0.2/24), `wg0` intercepts the request and recognises that it is intended for the VPN. It checks that it it has a pathway to 10.0.0.1 and confirms it does, from the `[peer]` section in the config above. 

It then uses the public key of the Wireguard server to authenticate 'back home' with the Wireguard server and likewise, the home Wireguard server authenticates with the client. This is the standard public key "handshake" with creates a shared symmetric key used for subsequent communication. 

This key is used to encrypt the data you want to send to 10.0.0.1 and then it is sent to the public address of the Wireguard server (119.32.45.67:51820) as an encrypted UDP packet. The Wireguard interface server uses the shared symmetric key to decrypt the packet and then sends it on to the local network address of the client you have been trying to reach. 

Note that the "Wireguard server" is really just another peer, the only difference is that it has port-forwarding capabilities. Typically, all your peers on the home local network will specify the real public IP of this peer in their configs (in `peer.Endpoint`).