It is possible to define your own custom symbol using an SVG-like syntax. A custom symbol is defined as follows:

```
.symbol KEY
    <pins>
    </pins>
    <drawing>
    </drawing>
.endsymbol
```

The symbol definition is in XML format, and has a `<pins>` tag containing all pins, as well as a `<drawing>` tag that describes how the component should be drawn.

## Pins

Pins are defined as follows:

```
<pin x="5" y="-2" nx="-1" ny="0" name="hey" alias="alias1 alias2" description="this is a description" />
```

This defines a pin at a location `(5, -2)`, and it gives the pin a normal (direction) of `(-1, 0)`. This means the pin will point to the left.
The normal is optional, leaving out `nx` and `ny` will allow this pin to be connected from any direction without the component orientation to be affected by wires connected to that pin. The description is also optional. Specifying a name allows the pin to be specified between `[` and `]`.
Aliases allow the pin to be referenced by multiple names. Separate the names in the alias attribute by spaces, comma's or semicolons.

## Drawing

SimpleCircuit does not exactly support all graphical possibilities defined by the SVG standard. It has support for the following elements:

* line: `<line x1="x1" y1="y1" x2="x2" y2="y2" />`
* circle: `<circle cx="cx" cy="cy" />`
* path: `<path d="..." />`
  - Paths do not support arcs, but it should support all other types of paths like bezier curves.
* polygon: `<polygon points="..." />`
* polyline: `<polyline points="..." />`
* text: `<text x="x" y="y" nx="nx" ny="ny" value="text" />`
  - Note that `nx` and `ny` indicate how the text should expand. For example, `nx="1" ny="0"` will make sure the text is centered and on the right of the point.

Note that the Y-axis points *down* (that is how SVG images do it), which is not the same how SimpleCircuit defines up and down when specifying wires.

These graphical elements can also be assigned a class-attribute, and a `begin="..."`, `middle="..."` and/or `end="..."` attribute. The three last each can have a value of `"arrow"`, `"slash"` or `"dot"` which will add a marker at the begin/middle/end of the type arrow/slash/dot. For example:

```
.symbol ARROW
    <pin name="A" x="0" y="0" nx="-1" ny="0" />
    <pin name="B" x="10" y="0" nx="1" ny="0" />
    <drawing>
        <line x1="0" y1="0" x2="5" y2="-5" end="arrow" />
        <line x1="8" y1="0" x2="10" y2="0" />
    </drawing>
.endsymbol
R <a 45> ARROW(flip) <a 45> R
```

This will make a slanted arrow component that can be connected to a wire. Any custom symbol can also be flipped (if possible) using the `flip` variant.

### Tips using custom components
Given the similarities with SVG, it is possible to first draft the component in an SVG editor, and then copy-paste the contents into the `<drawing>` tag by opening the SVG file in a text editor. Note that the style attribute will be copied to the symbol.

In many cases, the origin, scale and or rotation may be incorrect for usage in SimpleCircuit. You can use the `offset`, `scale` and `rotate` attribute on the `<drawing>` tag respectively to apply an additional transformation.

For example:
```
.symbol MYSYMBOL
    <pin x="0" y="0" />
    <!-- Rotate the drawing by 45 degrees (north-east) -->
    <drawing rotate="45">
        <!-- This is a line to the right, but gets rotated around (0, 0) -->
        <path d="M0 0 L10 0" style="stroke: red;" />
    </drawing>
.endsymbol

X <r> MYSYMBOL
```