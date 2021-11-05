# Components

Components are the building blocks that can be interconnected using **wires** via their **pins**. A list of available components can be find by clicking the "Show components" button in the [online version](https://svenboulanger.github.io/SimpleCircuit/).

Components can be **anonymous**, or **named**. If you give a component the shortest name possible (like `R` for a resistor), then the component is anonymous and cannot be re-referenced later. If you give the component a longer name (like `R1` for a resistor), then the component is named and will be re-referenced when the same name is used later (e.g. writing `R1` in multiple places will always refer to the same resistor).

Components can have **properties** that can be set using the statement:

```
- component.property = value
```

The available properties are shown in the online version along with the components. Values can be strings, booleans or numbers. For example:

```
- R1.Flipped = true
```

## Referring pins

Pins can be referred to by using `[` and `]`. For example, `R1[p]` references the pin named `p` of the resistor `R1`. The pin description can appear before (`[p]R1`), after (`R1[p]`) or both (`[p]R1[n]`) depending on where it appears in a component chain discussed below.

# Wires

Wires are the connections between pins. They have a direction and optionally a fixed length. A wire definition is defined between `<` and `>`, and within these brackets the wire can change direction multiple times. In that case, the wire is internally split in multiple segments that are treated as separate wires.

A wire has a certain direction, and optionally a distance or a minimum distance. The direction can be one of the following:

| Identifiers | Direction |
|:------------|:----------|
| `n` or `u`  | North or upward direction. |
| `e` or `r`  | East or right direction. |
| `s` or `d`  | South or downward direction. |
| `w` or `l`  | West or left direction. |
| `a` | Any direction specified by an angle immediately following it. E.g., `a -30` rotates 30 degrees clockwise, where 0 degrees is pointing right. |
| `ne` | North-east (right-upward) direction. Same as `a 45` |
| `se` | South-east (right-downward) direction. Same as `a -45` |
| `sw` | South-west (left-downward) direction. Same as `a -135` |
| `nw` | North-west (left-upward) direction. Same as `a 135` |

Following the direction, a fixed distance can be specified by adding a number after the wire. Or, the direction can be followed by a `+` and a number that indicates a _minimum_ length.

The algorithm will try to minimize the length of all the wires that don't have a fixed length at the same time, while still making sure that all the lengths are above 10 units in length.

For example, `<u a -20 d +25>` means a wire going up, then going right -20 degrees sloped downwards, then down by _at least_ 25 units.

# Chains

A chain is a connected string of components. It combines wires and components in a single statement. For example:

```
GND <u> V1
```
![example 1](https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_1.svg)

This chain defines an _anonymous_ ground, then a wire that goes up (`u`), and finally a named voltage source (`V1`). By default, the wire in this example will start in the _last_ pin of the ground symbol, and will end in the _first_ pin of the voltage source. The order of pins is internal to the program, often chosen in such a way to cover the most common cases.

If you want a wire to connect to specific pins, then you can choose to use the following syntax:

```
R <r> [p]OA1[n] <l u> GND
```
![example 2](https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_2.svg)

The first wire to the right (`<r>`) starts in the final pin of the resistor, and will end in pin `p` of the named opamp `OA1` (this is the positive pin). The second wire (`<l u>`) starts in the pin `n` of the same opamp (this is the negative input) and then goes on to the ground symbol.

| :warning: WARNING          |
|:---------------------------|
| Most pins have a fixed orientation. If you violate these pin directions, SimpleCircuit will usually generate a warning. For example, let's take `X <r> R <u> X`. The wire `<r>` means that pin `a` of the resistor should be pointing left, while the `<u>` means that pin `b` should be pointing up. Both cannot be true at the same time because the pins of a resistor point in opposite directions, so SimpleCircuit generates a warning. Instead, change it to `X <r> R <r u> X` to get rid of the warning. |