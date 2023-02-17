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
| Sections are not the same as subcircuits! While sections allow for grouping names together, their relative orientation and location is not fixed. |

Sections can also be created using a previously defined section as a template. The syntax for that is 

```
// Representing a section A
.section A
GND1 <u r> R <r> X1
.endsection

// Templated section
.section B A
```

It works by finding the defined section block called `A`, and parsing its contents again but assuming it is inside a `.section B` block.

<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_sections_1.svg#gh-light-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_sections_1.svg#gh-light-mode-only" />
</a>
<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_sections_1_dark.svg#gh-dark-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_sections_1_dark.svg#gh-dark-mode-only" />
</a>

The components that are in section `B` are now distinct from those in `A`. This means that you can still change properties, variants and connections to components inside the section. For example, adding this line to the last example:

```
B/GND1(signal)
```

<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_sections_2.svg#gh-light-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_sections_2.svg#gh-light-mode-only" />
</a>
<a href="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_sections_2_dark.svg#gh-dark-mode-only">
  <img src="https://raw.githubusercontent.com/svenboulanger/SimpleCircuit/master/docs/images/sample_wiki_sections_2_dark.svg#gh-dark-mode-only" />
</a>