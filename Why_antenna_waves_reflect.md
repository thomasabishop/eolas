---
tags:
  - electromagnetism
  - radio
  - physics
created: 14/06/2026 17:31
updated: 2026-07-17T19:49
---
When the electromagnetic wave [reaches the end of the antenna](Antennas_in_more_depth.md) why does it reflect back? Why doesn't the wave just stop when it runs out of conductor?

To understand this we need to understand the interplay between the wave's [Voltage](Voltage.md)  and [current](Current.md). At the tip of the antenna the charge that is accumulated piles up. This accumulation is the rise in voltage: there is now a surfeit of charge of a given polarity (positive or negative) at one end, and a deficit of charge at the other end with a different polarity (because this is alternating current). The electrons at the tip are therefore attracted back down the wire, to the other polarity which causes the reflection.

Things are different at the midpoint of the wire, current is high because electrons are all flowing in one direction and not bunching making the voltage lower.

As an analogy, we can think of think of the interplay of voltage and current as like a pendulum. The pendulum has the most kinetic energy at the bottom of the well as it swings through. At the top, it has the most potential energy when it is static, waiting to drop.

![](img/pendulum-analogy.svg)


### Relationship to alternating current 

This accretion-and-release cycle explains how the charge behaves _in the wire once
power is supplied_, but it doesn't explain why the voltage flips polarity in the
first place. 

That flip is caused by the power supplied via the feedline being
alternating current.  An AC source at the feed reverses its push on the charge each time it flips, driving charge to pile up at one end, then the other. This is what sustains the back-and-forth sloshing along the wire.

The natural forces of charge attraction and repulsion don't *drive* this ongoing
reversal; they are the wire's response to the AC's push  The forces are always present, but on their own they would only ring briefly and die away. It is the AC source that keeps the reversal going indefinitely.

Returning to the pendulum: it never sets itself moving, someone has to push it.
But the *kind* of push matters. A single shove sends it swinging back and forth on
its own, until friction bleeds the energy away and it stops. To keep it swinging
indefinitely you have to push it rhythmically, once per swing, in time with its
motion. Each push tops up the energy that would otherwise drain away. AC is that rhythmic pushing: not one push but a repeated, timed drive that keeps the oscillation alive. 
