---
tags:
  - linux
  - Debian
  - mqtt
created: 2026-04-20T18:19
updated: 2026-04-22T14:16
---

## Install

```sh
sudo apt install mosquitto
```

This just installs the broker and you can start publishing straight away but if
you want to view the incoming requests to the given topic you need to install
the client package:

```sh
sudo apt install mosquitto-clients
```

## Config

At `/etc/mosquitto/mosquitto.conf`.

Most important lines:

```
listener 1883
allow_anonymous true
```

This means `mosquitto` will run on port:1883 and that I am not using
authentication with requests to the broker.

### Websockets

In order to enable [websockets](./Web_sockets.md), must create a config file at
`/etc/mosquitto/mosquitto.conf/websockets.conf`:

```
# /etc/mosquitto/mosquitto.conf/websockets.conf`
listener 8083
protocol websockets
```

This is only relevant if you require access from outside of the local network.

## Basic usage

## Create a topic

```sh
mosquitto_sub -d -t test_topic
```

The above works if you are running the subscription from the device that hosts the broker. If you are subscribing from another machine, use:

```sh
 mosquitto_sub -h 192.168.178.49 -p 1883 -d -t test_topic
```
This then enters listening mode and takes control of terminal:

```
$ mosquitto_sub -d -t test_topic
Client (null) sending CONNECT
Client (null) received CONNACK (0)
Client (null) sending SUBSCRIBE (Mid: 1, Topic: test_topic, QoS: 0, Options: 0x00)
Client (null) received SUBACK
Subscribed (mid: 1): 0
```

## Publish to a topic

From my other machine I install `mosquitto` and:

```sh
mosquitto_pub --host 192.168.68.53 --port 1883 --topic test_topic --message 'hello world'
```

This registers on the broker device:

```
Client (null) received PUBLISH (d0, q0, r0, m0, 'test_topic', ... (11 bytes))
hello world
```

## Topics are inherently ephemeral

Once you exit from `mosquitto_sub` the topic ceases to exist. You can't then
relisten to the topic later as it hasn't persisted.

Topics are ephemeral routing labels, not persistent database entities. Think of
them more like radio frequencies. They only exist whilst they are transmitting.
