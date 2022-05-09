Global options allows some options to be applied everywhere without having to specify it for every single component or wire. The syntax is as follows

```
.options Key1 = Value1 Key2 = Value2 ...
```
Where the key-value pairs are listed under the "Help"-tab under the "Global options" dropdown list ([link](https://svenboulanger.github.io/SimpleCircuit/)).

These options typically only apply for any components and wires that come after it. For example:

```
.options MinimumWireLength = 5
// From now on, all wires will have a minimum length of 5, instead of the default 10.
// All components will be spaced closer together where possible.
```