It is possible to define subcircuits that can be reused. These subcircuits are solved first separately, and the relative position and orientation of these components are fixed. The subcircuit as a whole can then be used as a single component. A subcircuit can be rotated, mirrorred and translated.

For example, the following subcircuit defines a low-pass RC filter subcircuit called `lpf`, and it has 2 pins: `R1[p]` and `diroutput[out]`.

```
.subckt lpf R1[p] diroutput[out]
R1 <r> Xo <d> C1 <d> GND2
Xo <r> diroutput
.ends
```

You can specify any pin of other components as the pin for the subcircuit. After the definition, the subcircuit can be used like any other component. A cascade of several low-pass filters can look like this for example:

```
gnd <u> V <u r> lpf1 <r> lpf2 <r> lpf3
```

If you want to refer to a specific pin, you can use the format `component_pin`. For example:

```
gnd <u> V <u r> [R1_p]lpf1
lpf1[diroutput_out] <r d> C <d> gnd
```