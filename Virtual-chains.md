In many cases you want to align or space components. This can be done by using *virtual chains*. The syntax is

```
(X chain)
(Y chain)
```
The X or Y at the start indicates along which axis you want to space/align components. The chain works much like a regular chain, except that any wires defined in the chain are *not* drawn. For example:

```
(X GND1 <r 0> R1)
(X GND1 <u> R1)
(X GND1 <u d u d> R1)
```

All these virtual chains will align `GND1[p]` and `R1[p]` along the X-axis, because a an the wire would result in that kind of alignment, but, the wire is *not* drawn.

This way you can also enforce minimum distances between elements. For example:

```(Y A1 <u +50> A2)```

This will vertically space the amplifier `A1[o]` (output pin) and the negative input (first pin) of `A2` by at least 50 units.