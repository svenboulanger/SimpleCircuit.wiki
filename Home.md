Welcome to the SimpleCircuit wiki!

This will give a more in-depth tutorial on how to use the scripting features to their fullest.
You can find the information using the links in the sidebar.

# Running the application in the browser

SimpleCircuit is created using C# and it is possible to use Blazor WASM to run the tool in the browser. It has been [statically hosted as a GitHub page here](https://svenboulanger.github.io/SimpleCircuit/).

## Usage

On the left-hand side you can find 3 tabs:
- **Script**: the SimpleCircuit script editor that will describe the circuit.
- **Help**: useful links, demo's and documentation for the different components and options.
- **Libraries**: allow you to include custom libraries of components.

On the right-hand side you can find a preview of the scripted circuit and some buttons for exporting SVG, PNG or JPG files, sharing via URL, some options and a list of diagnostic messages. The application will automatically include the complete script with every exported SVG file as metadata (it cannot do this for PNG or JPG files). When you _upload_ an SVG file, it will search for that metadata and update the script in the editor. Uploading can be done by pressing the upload button, or by dragging an SVG file to the preview window.

The textbox simply represents the file name used for the script (for downloading). For the options button:

- **Fit to width**, **Fit to height**: If the generated drawing is wider/higher than the preview window, it will be automatically scaled down. If _off_, the drawing is not scaled and you will have to use scrollbars.
- **Render element bounds**: If _on_, the preview drawing will have bounding boxes drawn on top. When those bounding boxes are hovered with the mouse, they display the name of the component or wire. This can be useful to identify elements from the drawing.
- **Auto update**: If _on_, the preview drawing is updated automatically when the contents of the script change. If _off_, a refresh button will appear that has to be pressed manually to regenerate the drawing.

## Storage

The application uses your local storage to store the script and style that has been previewed last. If you accidentally refresh or quit the application, just open the page again and your last work should still be there.

## Errors and warnings

Errors and warnings is shown under the preview pane. If those errors/warnings have references to the script, you can click it to automatically navigate to the origin of the diagnostic message.