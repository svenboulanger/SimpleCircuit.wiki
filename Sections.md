# Sections

Sections allow a SimpleCircuit code to be subdivided hierarchically. This is especially useful for slightly larger circuits. For example,

```
// Representing a section A
.section A
GND1 <u r> R <r> X1
.endsection

// Representing a section B
.section B
X1 <r> C("C_L") <r d> GND1
.endsection

// We can now connect both sections
A/X1 <r> B/X1
```

Note that even though both sections contain a **named** ground `GND1` and point `X1`, they are not treated as the same component or point. Instead, their actual names will be `A/GND1` and `B/GND1` or `A/X1` and `B/X1` respectively. Within each section, it is not possible to access nodes and points from another section. The connection needs to be done outside.

This is especially useful if there are multiple larger blocks in the circuit, which might make it difficult to name each component differently. This is also useful for reusing code, where component names might be conflicting with other parts of the circuit.

| :warning: WARNING          |
|:---------------------------|
| Sections are not the same as subcircuits! While sections allow for grouping, they cannot be instanced multiple times like subcircuits, and the relative orientation of the components in the section is not fixed. Sections are merely a scheme for managing component *names*. |