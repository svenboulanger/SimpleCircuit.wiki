Components often allow specifying labels on them. Adding a label to a component can be done easily inline:

```
BLOCK("label")
BLOCK("1", "2")
```

Labels are usually attached to an *anchor point*. These anchor points can be indexed or named using:

```
BLOCK("label", anchor1=5) // Place label 1 on anchor 5
BLOCK("r", "s", anchor2="ne") // Place label 2 in the north-east of the block
```

You can also tweak other properties of labels in a similar way:

```
BLOCK("label", anchor1="ne", expand1=(1,-1), offset1=(2,-2))
```

The possible label properties are:

| Property | Description |
|:-:|-|
| `expand#` | Gives the overflow or spill direction of a label. This direction is local to the component, so it will rotate or flip along with the component it is attached to. |
| `offset#` | Gives an offset to the label in global coordinates. The offset will not rotate or flip along with the component it is attached to. |
| `anchor#` | Specifies the anchor point for the label. |
| `size#` | Specifies the label font-size. The default is 4. |
| `linespacing#, ls#` | Specifies the line spacing. The default is 1.5. |

For a lot of the components, anchor points can also be named, usually after compass directions, with an optional `i` attached for placing them _inside_ the box. For such a labeled box components, we have:

```
       nnw      n     nne
   wnw +----------------+ ene
       | nwi   ni   nei |
       |                |
     w | wi     c    ei | e
       |                |
   wsw | swi   si   sei | ese
       +----------------+
       ssw      s     sse
```

Similar names exist for diamond-shaped and ellipse-shaped components. However, the most general approach is to use anchor numbers.

Each additional label that is specified on a component will take up the next spot in the label anchor points. If all anchor points are used up, the label will start again from the first anchor point. There is no limit to how many labels can be specified on a component.