# Components

Components are the building blocks that can be interconnected using **wires** via their **pins**. A list of available components can be find by clicking the "Show help" button.

Components can be **anonymous**, or **names**. If you give a component the shortest name possible (like `R` for a resistor), then the component is anonymous and cannot be re-referenced later. If you give the component a longer name (like `R1` for a resistor), then the component is named and will be re-referenced when the same name is used later (e.g. writing `R1` in multiple places will always refer to the same resistor).

## Referring pins

Pins can be referred to by using `[` and `]`. For example, `R1[p]` references the pin named `p` of the resistor `R1`. The pin description can appear before (`[p]R1`), after (`R1[p]`) or both (`[p]R1[n]`) depending on where it appears in a component chain discussed below.

## Translating, rotating and scaling/mirroring

Components can optionally support translating, rotating and scaling. In the case of scaling/mirroring, usually a negative value can be used to mirror the component along one of its axes.

# Wires

Wires are the connections between pins. They have a direction and optionally a fixed length. A wire definition is defined between `<` and `>`, and within these brackets the wire can change direction multiple times. In that case, the wire is internally split in multiple segments that are treated as separate wires.
Wires can go up (`u`), left (`l`), right (`r`) or down (`d`).

The algorithm will try to minimize the length of all the wires that don't have a fixed length at the same time, while still making sure that all the lengths are above 10 units in length.

# Chains

A chain is a connected string of components. For example:

```
GND <u> V1
```
![example 1](https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_1.svg)

This chain defines an anonymous ground, then a wire that goes up (`u`), and finally a named voltage source (`V1`). By default, the wire in this example will start in the "last" pin of the ground symbol, and will end in the "first" pin of the voltage source. The order of pins is internal to the program, often chosen in such a way to cover the most common cases.

If you want a wire to connect to specific pins, then you can choose to use the following syntax:

```
R <r> [p]OA1[n] <l u> GND
```
![example 2](https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_2.svg)

The first wire to the right (`<r>`) starts in the final pin of the resistor, and will end in pin `p` of the named opamp `OA1` (this is the positive pin). The second wire (`<l u>`) starts in the pin `n` of the same opamp (this is the negative input) and then goes on to the ground symbol.

| :warning: WARNING          |
|:---------------------------|
| Most pins have a fixed orientation. If you violate these pin directions, SimpleCircuit will usually generated a warning. For example, let's take `X <r> R <u> X`. The wire `<r>` means that pin `a` of the resistor should be pointing left, while the `<u>` means that pin `b` should be pointing up. Both cannot be true at the same time because the pins of a resistor point in opposite directions, so SimpleCircuit generates a warning. Instead, change it to `X <r> R <r u> X` to get rid of the warning. |