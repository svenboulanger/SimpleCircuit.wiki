You can start experimenting by going to [online version](https://svenboulanger.github.io/SimpleCircuit/)!

# Components

Components are the building blocks that can be interconnected using **wires** via their **pins**. A list of available components can be find by clicking the "Help"-tab and opening the "Components" drop-down list.

## Anonymous or named components
Components can be **anonymous**, or **named**. If you give a component the shortest name possible (like `R` for a resistor), then the component is anonymous and cannot be referenced to elsewhere in the code. If you give the component a longer name (like `R1` for a resistor), then the component is named and can be referenced to when the same name is used later (e.g. writing `R1` in multiple places will always refer to the same resistor). This is useful for quickly making longer chains of components, for example:

```
R1 <u r> R <r d> R <d l> R <l u> R1
```
<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_1.svg#gh-light-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_1.svg#gh-light-mode-only" />
</a>
<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_1_dark.svg#gh-dark-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_1_dark.svg#gh-dark-mode-only" />
</a>

This makes a square of resistors (you can ignore the wires for now). Only the first and the last components are **named**, because they have to be recognized as a single resistor to complete the circle. All the intermediate **anonymous** resistors `R` will each be their own separate instance.

## Component properties
Components can have **properties** that can be set using the statement:

```
- component.property = value
```

The available properties are shown in the online version along with the components. Values can be strings, booleans or numbers. For example:

```
- R1.Flipped = true
```
This will flip the component around one of its axes.

## Variants

Many components have different variants, which are also listed in the online component help section. They can be thought of as tags that can change how the component is drawn. Variants are added and removed with the following syntax example

```
R(programmable)
// or
R(+programmable)
// or
- R1.programmable = true
```

Variants can also be removed by using the syntax example
```
R(-programmable)
// or
- R1.programmable = false
```

The version with parenthesis can be embedded in component chains. Our example of a circle of resistor could look as follows:
```
R1 <u r> R <r d> R(programmable) <d l> R <l u> R1
```

<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_2.svg#gh-light-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_2.svg#gh-light-mode-only" />
</a>
<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_2_dark.svg#gh-dark-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_2_dark.svg#gh-dark-mode-only" />
</a>

Only one resistor would receive the arrow over it to indicate a programmable resistor.

## Component pins

Pins can be referred to by using `[` and `]`. For example, `R1[p]` references the pin named `p` of the resistor `R1`. The pin description can appear before (`[p]R1`), after (`R1[p]`) or both (`[p]R1[n]`) depending on where it is needed for a component chain discussed below.
Most pins have multiple names, and any of them can be used to refer to the pin. The resistor `p` pin can also be referenced by `pos` and `a` for example.

# Wires

Wires are the connections between pins of the same or different components. They always have a direction and optionally a fixed or minimum length. A wire definition is defined between `<` and `>`, and within these brackets the wire can change direction multiple times.

A wire has the following syntax:
```
<u r>
```
This wire first goes up (`u`), and then right (`r`).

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

Following the direction, a fixed distance can be specified by adding a number after the wire. Or, the direction can be followed by a `+` and a number that indicates a _minimum_ length. For example:

```
<u +5> // A wire that goes up at least 5 units, but could be longer
<d 0> // A wire that points downwards, but has a fixed length of 0
<nw> // A wire that goes north-west, and has a minimum length set by the global options
```

The algorithm will try to minimize the length of all the wires that don't have a fixed length at the same time, while still making sure that all the lengths are above 10 units in length.

For example, `<u a -20 d +25>` means a wire going up, then going right -20 degrees sloped downwards, then down by _at least_ 25 units.

It is also possible to change the line style by either adding the word `dashed` or `dotted` somewhere in the wire. Doing so will style the whole wire (and not just one wire segment). Alternatively, an arrow can be added by adding the `arrow` keyword to the end of the wire definition.

# Chains

A chain is a connected string of components. It combines wires and components in a single statement. For example:

```
GND <u> V1
```

<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_3.svg#gh-light-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_3.svg#gh-light-mode-only" />
</a>
<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_3_dark.svg#gh-dark-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_3_dark.svg#gh-dark-mode-only" />
</a>

This chain defines an _anonymous_ ground, then a wire that goes up (`u`), and finally a named voltage source (`V1`). By default, the wire in this example will start in the _last_ pin of the ground symbol, and will end in the _first_ pin of the voltage source. The order of pins is internal to the program, often chosen in such a way to cover the most common cases.

If you want a wire to connect to specific pins, then you can choose to use the following syntax:

```
R <r> [p]OA1[n] <l u> GND
```

<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_4.svg#gh-light-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_4.svg#gh-light-mode-only" />
</a>
<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_4_dark.svg#gh-dark-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_4_dark.svg#gh-dark-mode-only" />
</a>

Note that it is important that the `[p]` appears before `OA1`, as that is where the previous wire will end. The `[n]` pin of `OA1` is where the next wire will start.

| :warning: WARNING          |
|:---------------------------|
| Most pins have a fixed orientation. If you violate these pin directions, SimpleCircuit will usually generate a warning. For example, let's take `X <r> R <u> X`. The wire `<r>` means that pin `a` of the resistor should be pointing left, while the `<u>` means that pin `b` should be pointing up. Both cannot be true at the same time because the pins of a resistor point in opposite directions, so SimpleCircuit generates a warning. Instead, change it to `X <r> R <r u> X` to get rid of the warning. |