In many cases you want to align or space components. This can be done by using *virtual chains*. The syntax is

```
(x chain)
(y chain)
(xy chain)
```
The X and/or Y at the start indicates along which axis you want to space/align components. The chain works much like a regular chain, except that any wires defined in the chain are *not* drawn. For example:

```
(x GND1 <r 0> R1)
(x GND1 <u> R1)
(x GND1 <u d u d> R1)
```

All these virtual chains will align `GND1[p]` and `R1[p]` along the X-axis, because the imaginary wire would lead to the that if it *were* drawn.
This way you can also enforce minimum distances between elements. For example:

```
(y A1 <u +50> A2)
```

This will vertically space the amplifier `A1[o]` (output pin) and the negative input (first pin) of `A2` by at least 50 units.