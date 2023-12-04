Parts of the circuit can be annotated by adding a box around parts of the circuit. The general syntax is

```
|<name> <label, properties and variants>|
<contents>
||
```

For example, placing an annotation box around a resistor can be done using

```
GND <u> V1 <u r> R1 <r d> R2 <d> GND
(y GND)

|ann1|
R1
||
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_annotations_1_dark.svg" />
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_annotations_1.svg" />
</picture>

Annotation boxes define a number of variants and properties that can control what they look like. They can also be labeled.

## Properties

| Property | Description |
|:-:|-|
| radius | If non-zero, the corners of the annotation box are rounded with this radius. |
| margin | Sets all margins to the same value (see below). |
| leftmargin, ml | Sets the margin on the left of components. |
| rightmargin, mr | Sets the margin on the right of components. |
| topmargin, mt | Sets the margin on the top of components. |
| bottommargin, mb | Sets the margin on the bottom of components. |
| wiremargin, wm | Sets the margin for wires. |
| wirestartmargin, wsm | When the annotation is a "poly" variant, sets the margin for the start of the wire. |
| wireendmargin, wem | When the annotation is a "poly" variant, sets the margin for the end of the wire. |
| tolerance, tol | When the annotation is a "poly" variant, sets the tolerance for coordinates of the annotation region that should be considered on the same side. This is used to be able to determine the placement of the annotation box label. |
| labelmargin, lm | The margin of the label to the edge. |

As all annotations can contain labels, the properties for managing labels can also be used.

## Variants

| Variant | Description |
|:-:|-|
| poly | If not added, then the annotation is a simple box. If added, then a convex polygon is constructed around all drawn components and wires included in the annotation, according to the margin-related properties above. |
| over | If added, the annotation box is placed over all previous components and wires. If not, then it is placed below all components and wires. |

## Examples

An example that shows how several of these can be used can be found here:

```
.variant wire jump

// External circuitry
GND <u> S1(push, "S_1") <u> Xtrigger <u> R2("R_2") <u r +20> Xr1c1 <r> Xvcc
Xvcc("8\nvcc") <u> POW("V_CC")
Xtrigger <r> Xtrig("2\ntrigger", forced, angle=90) <r +30> [inp]Atrigger

// R1 - C1
Xr1c1 <d> R1("R_1") <d> Xdischarge <d> Xthreshold <d> C1("C_1") <d> GND
Xdischarge <r> Xdisch("7\ndischarge", forced, angle=90)
Xthreshold <r +30> Xthresh("6\nthreshold", forced, angle=90) <r +30> [inp]Athreshold

(x Xdisch <r 0> Xthresh <r 0> Xtrig)

// Vcc resistor divider
Xvcc <d> |t555| R <d 15 x d> R <d x d> R || <d +15> Xgnd("1\ngnd", forced) <d> GND
X <r 10> Xp5 <r 10> [inn]Athreshold(diffin)
X <r> [inn]Atrigger(diffin)
Xp5 <u +60> Tp5("5")

(x Xthresh <r +25> Xvcc)

// Latch
Athreshold[o] <r d r +20> [b]ORrst <r> [r]LATCH1(flip)
Atrigger[o] <r n r> [s]LATCH1
LATCH1[nq] <r x r> INV1 <r> Tp3("3\nout")
X <u 35 r> [b]NPN1("Q1")
NPN1[e] <d> GND
Xdisch <r d +10> [c]NPN1
(x Athreshold <r 0> Atrigger)
Tp4("4\nreset") <d> INV <d r> [a]ORrst

(y Tp4 <u 0> Tp5)

// Add more stuff to the 555 annotation box
|t555 "555" anchor1=2 radius=2 mt=20|
Athreshold Atrigger NPN1 INV1
ORrst
|-----------------------------------|
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_annotations_2_dark.svg" />
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_annotations_2.svg" />
</picture>