---
tags:
  - linux
  - Debian
---

# Debian package management

> Can now actually do away with `apt-get` and just use `apt`

## Update and install package

```sh

sudo apt-get install <package_name>
```

## Update packages

```sh
sudo apt-get update
```

## Remove package and all deps it installed that are not used by another program

```sh
sudo apt autoremove <package_name>
`

```

## List installed packages

```
apt list --installed
```
