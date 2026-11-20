---
tags:
  - LoRa
created: 08/04/2026 14:57
updated: 2026-04-08T15:12
---
In general the Meshtastic network is a lot more noisy and saturated compared to Meshcore. This is for the following reasons:

- Meshcore distinguishes between client and repeater Nodes. In Meshtastic, every client also acts as a repeater. Consequently, each node is handling more messages than it otherwise would if it had a dedicated single responsibility. 
- Meshstastic sends telemetry frequently and by default whereas Meshcore is more parsimonious and you generally have to request telemetry from devices. More telemetry means more messages on the network
- In Meshtastic, every message is flood routed by default. In Meshcore, the first message is flood routed but then, once a successful path is found, it is reused for subsequent messages, unless it fails, in which case a flood route is sent to reestablish a successful path. If you wish to flood route in Meshcore, you have to specifically choose to. 

Both networks drop messages if they do not reach the recipient in a specified number of hops. As there is a lot more network traffic on Meshtastic, there are more hops and, consequently, more messages and acknowledgements get lost before they can reach their recipient. On this basis, Meshcore is more robust and more suited to the maintenance of a longer-term network, established network. 

This doesn't mean that Meshcore is "better" than Meshtastic. They have different intended uses. Meshtastic was designed for short-term, ad-hoc networks in the fields such as during hikes or festivals. Viewed in light of this, its droppage and flooding makes a lot more sense and is less of a concern if the users are a relatively small group of people in a limited geographical area. 