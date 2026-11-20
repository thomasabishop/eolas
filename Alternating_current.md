---
created: 20/07/2026 18:35
updated: 2026-07-30T19:55
tags:
  - physics
  - electricity
---
## Generation 

Alternating current is created via a generator, specifically, an **alternator**. This is a machine that exploits the [Faraday_Lenz_Law_for_Electromagnetic_Induction](Faraday_Lenz_Law_for_Electromagnetic_Induction.md) to generate a current. 

A shaft rotates a magnetic field around a set of stationary wire coils which induces a voltage in the coils. As the field rotates (represented by a magnet below) the voltage shifts polarity. Consequently, the direction of the current reverses based on the polarity. 

![](img/Pasted%20image%2020260720190011.png)

> Important clarification: it isn't that the current switches its direction from _positive to negative_ to _negative to positive_. Current always goes from _positive to negative_, it's just that _which terminal is positive/negative_ switches with each half rotation. It is in this sense that the current 'changes direction' along the wire.

The faster the shaft is rotated, the more rapid the shifts in polarity and current. 

## Transformers

One of the chief benefits of alternating current is that it provides a straightforward way to increase and reduce the generated voltage.

If we have an induced voltage in one coil and there is another coil nearby, the voltage in the former will transfer to the latter as a result of **mutual electromagnetic induction**. 

When this is deliberately configured, we have a **transformer**. A transformer can step voltage up or down from the powered (primary) coil to the un-powered (secondary) coil.

The current and voltage across the primary and secondary coils is based on the ratio of turns in the primary/secondary coils. 

A "step down" transformer has fewer turns on the secondary coil than on the primary. This means that the primary coil has high voltage/low current and the secondary coil has high current/low voltage:

![](img/Pasted%20image%2020260730195011.png)

A "step up" transformer has more turns on the secondary coil than on the primary. This means the primary coil has high current/ low voltage and the secondary coil has low current/high voltage.

![](img/Pasted%20image%2020260730195028.png)

## Power distribution 

Transformers are what makes large-scale power distribution possible. 

When power leaves the generation site, it does so at high (stepped-up) voltages and low (stepped-down) currents. Higher voltages can be transferred using smaller diameter wire meaning that less power is lost to resistance during transit. This voltage can then be transformed into higher currents at the point of distribution where higher currents are needed to power appliances. 