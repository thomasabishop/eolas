---
tags:
  - radio
  - antennas
created: 23/05/2026 17:33
updated: 2026-06-24T17:44
---
## Electromagnetic field generation

> expand the below in light of better AC understanding

AC current is pushed into the antenna wire. Because the voltage is constantly reversing, the electrons accelerate (change their direction and position). 

![](img/electron-field-propagation.png)

This oscillation creates an electromagnetic [field](Electrostatic_Force_and_Field.md) that propagates out from the wire. The electrons remain in the wire, the field detaches from the wire.

The more power, the more acceleration and thus the greater the force created by the field.

## Resonance 

When the field is generated, the wave travels along the wire as well as outward and away from it (this is the propagation that is, of course, the whole point of wireless radio transmission).

Depending on the length of the wire, it will take a certain amount of time for the wave to traverse the wire. The wave of course travels at the speed of light. 

![](img/antenna-wave-reflection.drawio.png)

The wave traverses the length from the [feed point](Feeders.md) to the tip. Along the way, energy continuously radiates out into space. When the remaining wave reaches the tip, the conducting material stops and it the wave has nowhere to continue on to — so it [reflects](Why_antenna_waves_reflect.md) back along the wire. Thus there is continuous radiation along the length, and reflection at the tip.

Resonance occurs when the **reflected part of the wave reinforces the wave** that is now traversing the wire. The two wavelengths match and are in sync.
 
When the two wavelengths are synchronised and consolidating each other, we have the most efficient form of transmission. In this state, the antenna is storing and releasing energy in a stable rhythmic pattern. This is the origin of the famous[standing wave](Impedance_and_antennas.md) since the resonance makes it appear static. 

The _standing wave ratio_ is a measurement of the degree of synchronisation. In practice 1:1 is rarely attainable. 1.5:1 is excellent and anything less that 2:1 is workable. 

## Wavelength 

![](img/half-wave-etc.drawio.png)

The wave travelling in the antenna has a wavelength. To form the standing wave at a certain frequency, the antenna has to be exactly half the length of the wave at that frequency. 

Due to this the following pattern emerges:

- longer wavelength = lower frequency = longer antenna
- shorter wavelength = higher frequency = shorter antenna 

And, obviously "half a wavelength" is always relative to the desired frequency. 

See [Wavelength_equations](Wavelength_equations.md) for more technical detail.

