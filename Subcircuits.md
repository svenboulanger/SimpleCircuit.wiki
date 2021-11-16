It is possible to define subcircuits that can be reused. These subcircuits are solved first separately, and the relative position and orientation of these components are fixed. The subcircuit as a whole can then be used as a single component. A subcircuit can have an orientation, scale and location on its own. The whole subcircuit is solved separately before anything else, and its layout is from then on fixed.

For example, the following subcircuit defines a low-pass RC filter subcircuit called `LPF`, and it has 2 pins: `R1[p]` and `DIRoutput[out]`.

```
.subckt LPF R1[p] DIRoutput[out]
R1 <r> Xo <d> C1 <d> GND2
Xo <r> DIRoutput
.ends
```

You can specify any pin of other components as a pin for the subcircuit. Use the `DIR` component if you want to specify a direction that continues from a wire without adding any graphical elements. After defining the subcircuit definition, the subcircuit can be used like any other component. A cascade of several low-pass filters can look like this for example:

```
GND <u> V <u r> LPF1 <r> LPF2 <r> LPF3
```

If you want to refer to a specific pin of the subcircuit, you can always use the format `component_pin`. For example:

```
GND <u> V <u r> [R1_p]LPF1
LPF1[DIRoutput_out] <r d> C <d> GND
```

While this pin name is always accessible, it can be quite verbose. This is why SimpleCircuit also tries to provide extra shorter pin names for each pin if possible. Here are the formats it tries:
- The name of the component without its leading key (e.g. the pin name `Rhi[a]` would resolve to `hi`).
- The latter combined with `_pin` (e.g. `Rhi[a]` becomes `a_a`).

If these names cause a name conflict, it is only added for the first pin.

This allows us to simplify the last example to

```
GND <u> V <u r> [R1_p]LPF1
LPF1[output] <r d> C <d> GND
```

Note that the pin `R1[p]` cannot be shortened because its name would start with a number (`1` and `1_p`).