## Settings

A simple way to make sigma's manipulation way more fluid is to batch edges rendering. Also, keeping edges to be rendered when the scene is moved or dragged. The following settings are dedicated to deal with these questions:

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

You may deactivate labels, and use [[tooltips]] to display information on demand instead:

 * **drawLabels**
   * Determines wether or not the labels should be drawn.
   * type: *boolean*
   * default value: `true`

Finally, you may deactivate edge drawing on highly connected graphs or very large graphs:

 * **drawEdges**
   * Determines wether or not the edges should be drawn.
   * type: *boolean*
   * default value: `true`

## WebGL vs Canvas vs SVG

## WebGL optimizations

### Edge Renderers

- `tapered`: fastest rendering because it is a single triangle instead of two triangles for the `line` renderer.

## Canvas optimizations


### Edge Renderers

- `line`: fastest rendering.
- `dashed` and `dotted` lines: slow rendering.
- `curve` and `curvedArrow`: slowest rendering, because of the computation of Bezier curves. They are also harder to index in the quad tree.