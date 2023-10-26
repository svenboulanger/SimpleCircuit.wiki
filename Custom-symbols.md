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
The normal is optional, and leaving out `nx` and `ny` give them a value of 0, which will allow the pin to be connected from any direction without the pin affecting the orientation of the component. The description is also optional. Specifying a name and/or alias allows the pin to be specified between `[` and `]`. Aliases allow the pin to be referenced by multiple names. Separate the names in the alias attribute by spaces, comma's or semicolons.

## Drawing

SimpleCircuit does not exactly support all graphical possibilities defined by the SVG standard. It has support for the following elements:

* line: `<line x1="x1" y1="y1" x2="x2" y2="y2" />`
* circle: `<circle cx="cx" cy="cy" r="r" />`
* path: `<path d="..." />`
* polygon: `<polygon points="..." />`
* polyline: `<polyline points="..." />`
* group: `<g>` with support for the transform definition.
* text: `<text x="x" y="y" nx="nx" ny="ny" value="text" />` with limited options.
  - Note that `nx` and `ny` indicate how the text should expand. For example, `nx="1" ny="0"` will make sure the text is centered and on the right of the point.
* label: `<label x="x" y="y" nx="nx" ny="ny" />` defines a label anchor point.

Note that the Y-axis points *down* (that is how SVG does it).

These graphical elements can also be assigned a `class`, `style`, `marker-start` and/or `marker-end` attribute. The `class` and `style` attributes both act like regular HTML. The `marker-start` and `marker-end` attributes allow specifying markers at the start or end of a `polyline`, `line` or `path`. Multiple markers can be combined by separating them by a space or `+`. The available markers at the moment are:

- `arrow`: An arrow pointing away from the line.
- `rarrow`: An arrow pointing towards the line.
- `erd-many`: A "many" symbol used in Entity-Relationship Diagrams.
- `erd-one`: A "one" symbol used in Entity-Relationship Diagrams.
- `erd-one-many`: A "one or many" symbol used in Entity-Relationship Diagrams.
- `erd-only-one`: An "only one" symbol used in Entity-Relationship Diagrams.
- `erd-zero-many`: A "none or more" symbol used in Entity-Relationship Diagrams.
- `erd-zero-one`: A "zero or one" symbol used in Entity-Relationship Diagrams.
- `plus`: A small plus next to the wire.
- `minus`: A small minus next to the wire.
- `slash`: A slanted line at the end of the line.

For example:

```
.symbol ARROW
    <pins>
        <pin name="A" x="0" y="0" nx="-1" ny="0" />
        <pin name="B" x="10" y="0" nx="1" ny="0" />
    </pins>
    <drawing>
        <line x1="0" y1="0" x2="5" y2="-5" marker-end="arrow" />
        <line x1="8" y1="0" x2="10" y2="0" />
    </drawing>
.endsymbol
R <a 45> ARROW(flip) <a 45> R
```

This will make a slanted arrow component that can be connected to a wire. Any custom symbol can also be flipped (if possible) using the `flip` variant.

### Tips using custom components

Given the similarities with SVG, it is possible to first draft the component in an SVG editor, and then copy-paste the contents into the `<drawing>` tag by opening the SVG file in a text editor.

In many cases, the origin, scale and or rotation may be incorrect for usage in SimpleCircuit. You can use the `offset`, `scale` and `rotate` attribute on the `<drawing>` tag to apply an additional transformation for drawing. The pin definition will not be subjected to this transformation, so it is purely for the drawing components.

For example:
```
.symbol MYSYMBOL
    <pins>
        <pin name="0" x="0" y="0" />
    </pins>

    <!-- Rotate the drawing by 45 degrees (north-east) -->
    <drawing rotate="45">
        <!-- This is a line to the right, but gets rotated around (0, 0) -->
        <path d="M0 0 h10" style="stroke: red;" />
    </drawing>
.endsymbol

X <r> MYSYMBOL
```

## Variants

Variants can be defined on nearly all tags in a symbol definition. This makes it possible to define reusable components with different variations in graphical representation. Specifying whether a tag is drawn or not is done by using the `variant` attribute. The value of the variant is an expression that is evaluated when encountered. The available variant operators are:
- `!` or `not` for the unary inversion operator.
- `and` for the binary and operator.
- `or` for the binary or operator.
- `(` and `)` for grouping expressions.

For example:

```
<pin name="a" x="0" y="0" nx="1" ny="0" variant="!A and (B or C)" />
```

This pin definition is only added/included in the symbol if the symbol does not have the variant `A`, and it has either `B` or `C` specified.

In many cases, the `variant` attribute can be just specified on the tag itself, but if you wish to group multiple tags together without explicitly grouping them with the `<g>` tag, you can use the `<v>` tag instead, which does not result in an extra tag in the rendered SVG. For example:

```
.symbol TEST
    <pins>
        <pin name="left" x="0" y="0" />
        <pin name="right" x="10" y="0" variant="twosided" />
    </pins>
    <drawing>
        <circle cx="5" cy="0" r="5" />
        <v variant="twosided">
            <!-- Anything in here is only drawn if the "twosided" variant is specified -->
            <line x1="2" y1="0" x2="8" y2="0" marker-end="arrow" />
            <line x1="2" y1="-2" x2="2" y2="2" />
        </v>
    </drawing>
.endsymbol
X <r> TEST(twosided) <r> TEST
```

## Libraries

It is possible to make an XML file with custom symbols, and load them in the online SimpleCircuit tool. In order to load the XML, simply drag the XML file over the drop zone (the preview). The XML file will be stored in the browser's *local storage* of the browser such that it can be loaded the next time you start the web tool. Removing, enabling or disabling previously loaded libraries can be managed from the *Libraries* tab. Enabled libraries will also show up in the *Help* tab, with their documentation, like any other component.

The XML file should have the format:

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<symbols>
    <symbol key="KEY1" description="Description of KEY1." category="Category">
        <pins>
        </pins>
        <drawing>
        </drawing>
    </symbol>
    <!-- More symbol tags can follow -->
</symbols>
```

Note however that the library settings are **not** saved in the SVG file. So if you load the SVG file from another browser or PC, you will likely not see the same circuit diagram, unless the relevant libraries are loaded in both browsers.