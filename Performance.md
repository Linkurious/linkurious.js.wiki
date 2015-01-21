### Browser performance

We have observed in general that linkurious.js runs faster on Chrome 23+, Chromium 23+ and Internet Explorer 10+.

### Settings

A simple way to make sigma's manipulation way more fluid is to batch edges rendering, and to prevent edges to be rendered when the scene is moved or dragged. The following settings are dedicated to deal with these questions:

 * **batchEdgesDrawing**
   * Indicates if the edges must be drawn in several frames or in one frame, as the nodes and labels are drawn.
   * type: *boolean*
   * default value: `false`
 * **hideEdgesOnMove**
   * Indicates if the edges must be hidden during dragging and animations.
   * type: *boolean*
   * default value: `false`
 * **canvasEdgesBatchSize**
   * The number of edges to draw per batch in the Canvas renderer when the setting **"batchEdgesDrawing"** is true.
   * type: *number*
   * default value: `500`
 * **webglEdgesBatchSize**
   * The number of edges to draw per batch in the WebGL renderer when the setting **"batchEdgesDrawing"** is true.
   * type: *number*
   * default value: `1000`

Deactivating the hovering features will disable the spatial indexing by the quad trees, thus gaining performance:

 * **enableHovering**
   * If set to `false`, the nodes cannot be hovered.
   * type: *boolean*
   * default value: `true`
 * **enableEdgeHovering**
   * If set to `true`, the edges can be hovered.
   * type: *boolean*
   * default value: `false`

You may deactivate labels:

 * **drawLabels**
   * Determines wether or not the labels should be drawn.
   * type: *boolean*
   * default value: `true`

Finally, you may deactivate edge drawing on highly connected graphs or very large graphs:

 * **drawEdges**
   * Determines wether or not the edges should be drawn.
   * type: *boolean*
   * default value: `true`

### WebGL vs Canvas vs SVG

* **Canvas** is supported in all modern browsers. It is a great tradeoff between flexibility and performance. We recommend to display up to 5 000 nodes and 8 000 edges with this technology.
* **WebGL** needs a graph card and is thus not suitable to all clients, but it unlock the graph size boundaries. It is great to display large graph withs a layout previously computed (e.g. from [Gephi](http://gephi.github.io/)) because the graphic card memory is loaded only once. We recommend to display up to 20 000 nodes and 30 000 edges with this technology.
* **SVG** is partially supported and is still under active development. It is great for interactivity and animations but performances drop quickly with the number of displayed items. We recommend to display up to 500 nodes and 1 000 edges with this technology. Notice that an [SVG export plugin](https://github.com/Linkurious/sigma.js/tree/linkurious-version/plugins/sigma.exporters.svg) is available to generate files for Inkscape or Adobe Illustrator.

See the [[Compatibility table]] of renderers and plugins.

### WebGL optimizations

#### Edge Renderers

- `tapered`: fastest rendering because it is a single triangle instead of two triangles for the `line` renderer.

### Canvas optimizations


#### Edge Renderers

- `line`: fastest rendering.
- `dashed` and `dotted` lines: slow rendering.
- `curve` and `curvedArrow`: slowest rendering, because of the computation of Bezier curves. They are also harder to index in the quad tree.