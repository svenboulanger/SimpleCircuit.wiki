It is possible to define subcircuits that can be reused and instanced multiple times. These subcircuits are solved first separately, and the relative position and orientation of these components are fixed for any instances of the subcircuit. 
A subcircuit instance can have its own orientation, scale and location.

For example, the following subcircuit defines a low-pass RC filter subcircuit called `LPF`, and it has 2 pins: `R1[p]` and `DIRoutput[out]`.

```
.subckt LPF R1[p] DIRoutput[out]
R1 <r> Xo <d> C1 <d> GND2
Xo <r> DIRoutput
.ends
```

You can specify any pin of any component in the subcircuit to be used as a pin for subcircuit instances. After defining the subcircuit definition, the subcircuit can be used like any other component, which also means they can be **named** or **unnamed**. A cascade of several low-pass filters can look like this for example:

```
GND <u> V <u r> LPF1 <r> LPF2 <r> LPF3
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_subckt_1_dark.svg" />
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_subckt_1.svg" />
</picture>

If you want to refer to a specific pin of the subcircuit, you can always use the format `component_pin`. For example:

```
GND <u> V <u r> [R1_p]LPF1
LPF1[DIRoutput_out] <r d> C <d> GND
```

While this pin name is always accessible, it can become quite verbose. This is why SimpleCircuit also tries to provide extra shorter pin names for each pin if possible. Here are the formats it tries:
- The name of the component (e.g. the pin name `Rhi[a]` would resolve to `Rhi`).

If these names cause a name conflict, it is only added for the first pin in the list. This allows us to simplify the last example to

```
GND <u> V <u r> [R1]LPF1
LPF1[DIRoutput] <r d> C <d> GND
```

Sometimes, you may wish to use a point (`X`) as a pin for the subcircuit. While this is certainly possible, a point does not have any direction, which might make it difficult to change the subcircuit orientation. In such cases, you can use the `DIR` component to act as an intermediate.