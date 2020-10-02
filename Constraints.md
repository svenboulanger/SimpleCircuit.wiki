You can add constraints to the SimpleCircuit script to align or fix parts of the circuit to your liking. It supports very simple expressions (addition, multiplication, etc.).

```
GND1
GND2

- GND1.x = GND2.x + 50
```

This example creates two grounds (they are component chains that each just create a single ground symbol). The constraint is written at the end, where we state that GND1 should have an x-coordinate that is 50pts more right than that of GND2.

Constraints will add an extra equation to the solver and tries to use it to fill in unknown values (like wire lengths, orientations, etc.). In case a constraint conflicts with another constraint, it is not necessarily clear which constraint will take precedence (a quick fix might be changing the order of the statements in that case). For that reason, it is recommended to avoid over-constraining the circuit as much as possible.