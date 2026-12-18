---
tags: [caddy, homelab, servers]
---

Settings configured in`/etc/caddy/Caddyfile`.

Used to set up HTTPS on LAN.

```
{
    local_certs
    skip_install_trust
}
```

Every site gets a certificate from Caddy's own
[CA](./Certificate_authorities.md) rather than Let's Encrypt, which would fail
as it's LAN.

Then add your domains, for example:

```
openhamclock.home.arpa {
	reverse_proxy 192.168.178.61:3000
}


eolas.home.arpa {
	handle_path /api/* {
		reverse_proxy 192.168.178.71:3001
	}
	reverse_proxy 192.168.178.71:3000
}
```

`handle_path` means that it is adding `/api/` to requests to that endpoint.
