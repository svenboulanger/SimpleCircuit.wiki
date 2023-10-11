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

You can also tweak the position and orientation of labels in a similar way:

```
BLOCK("label", anchor1="ne", expand1=(1,-1), offset1=(2,-2))
```

The `expand#` property will tell SimpleCircuit in which direction label `#` can expand without hitting too many other things. This expansion direction is local to the component, so if the component is rotated, scaled, or flipped, the expansion direction will transform accordingly.
The `offset#` property will tell Simplecircuit how much the label is offset compared to its anchor point. Unlike the expansion direction, text is simply offset in global coordinates and not transformed along with the component.
The `anchor#` property will tell SimpleCircuit which anchor point to use. For a lot of the components, anchor points can also be named, usually after compass directions. For example, for a "box", we have:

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

Each label that is specified on a component will take up the next spot in the label anchor points. If all anchor points are used up, the label will start again from the first anchor point. There is no limit to how many labels can be specified on a component.