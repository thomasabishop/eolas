---
tags:
  - radio
created: 25/05/2026 16:23
updated: 2026-06-12T19:41
---
Frequency can be expressed as a function of the wavelength and speed of light:

$$
f = \frac{c}{\lambda}
$$
The wave frequency (measured in Hz) is equal to the speed of light divided by the wavelength (symbolised by lambda).

In practice, when finding antenna lengths, we modify the equation.

First, we rearrange to get the wavelength:

$$
\lambda = \frac{c}{f}
$$

Since the length of the antenna is [half a wavelength](Antennas_in_more_depth.md), to find the antenna length we need to divide the result by two, thus we we can say that $L$ (antenna length) is:

$$
L = \frac{\lambda}{2}
$$

We can reformulate the above to include the division by two and the wavelength formula to the equation:

$$
L = \frac{c}{2f}
$$

This substitution works because dividing by 2 is the same as multiplying by a half. 

This equation means: take the speed of light, divide it by the frequency and divide that by 2.

The speed of light in meters is 300 million meters per second (300,000,000) but if we use MHz for the frequency we can divide 300,000,000 by a million to give 300 which is easier.