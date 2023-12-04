It is possible to style components and wires using CSS ([A Quick Guide to CSS](https://www.technologyuk.net/computing/website-development/introduction-to-css/quick-guide-to-css.shtml)). By inspecting the SVG preview image (right-click somewhere in the SVG-image and select "Inspect"), you can quickly determine the structure and style accordingly.

Additional CSS is specified as follows:

```
.css
/* Your CSS goes here */
.endcss
```

Components usually end up as their own group-tag element (`<g>`). Each of those svg-element in the rendered image will have the following HTML attributes:
- A class that indicates the type of element (like `resistor` or `capacitor`).
- An id that agrees with the naming used in the script (like `id="R1"`, or `id="R-1"` for anonymous/unnamed elements).

Usually these attributes are specified on a group of elements. For example, a resistor typically has this kind of SVG presence:
```html
<g class="resistor" id="R-1">
    <line x1="-6" y1="0" x2="-8" y2="0" class="wire"></line>
    <line x1="6" y1="0" x2="8" y2="0" class="wire"></line>
    <polyline points="-6,0 -5,-4 -3,4 -1,-4 1,4 3,-4 5,4 6,0"></polyline>
</g>
```

You can for example give all resistors a special color by adding a line in the CSS style:
```css
.resistor polyline { stroke: red; }
```

Or you can choose to only highlight the resistor named `R1` as follows:
```css
#R1 polyline { stroke: red; }
```

In the event that you want to select classes or identifiers that contain a `/` (using sections), you then need to escape them using a backslash first. For example:
```css
/* this will highlight a resistor Ra inside section S1 */
#S1\/Ra polyline { stroke: red; }
```