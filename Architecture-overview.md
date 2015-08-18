
## Files

```
src/
├── captors/                  - mouse and touch events
│   ├── mouse
│   └── touch
├── classes/
│   ├── camera                - handle coordinate system
│   ├── configurable          - add a settings() object
│   ├── dispatcher            - event system
│   ├── graph                 - graph manipulation (add nodes, remove edge,
|   |                           find node,...)
│   └── quad                  - quadtree indexation for nodes and edges
├── conrad                    - job management system
|                               (only used when drawing the edges by batch)
├── middlewares/
│   ├── copy                  - copy read prefix to write prefix
│   └── rescale               - adapt the graph coordinates to fit the bounds
├── misc/
│   ├── animation             - animate coordinates
│   ├── bindDOMEvents         - SVG events (click, pan, hovers)
│   ├── bindEvents            - canvas and webgl events (same events)
│   └── drawHovers            - update the hover visuals
├── renderers/
│   ├── renderers.def         - use webgl if available else use canvas
│   ├── renderers.canvas      - render a graph using canvas
│   ├── canvas/               - here are all the specific renderers
|   |   |                       (nodes, node hovered, edges,...)
|   |   |                       `def` being the default one
│   │   ├── edgehovers.arrow
│   │   ├── edgehovers.curvedArrow
│   │   ├── edgehovers.curve
│   │   ├── edgehovers.def
│   │   ├── edges.arrow
│   │   ├── edges.curvedArrow
│   │   ├── edges.curve
│   │   ├── edges.def
│   │   ├── extremities.def
│   │   ├── hovers.def
│   │   ├── labels.def
│   │   └── nodes.def
│   ├── renderers.svg        - render using svg
│   ├── svg/                 - svg specific renderers
│   │   ├── svg.edges.curve
│   │   ├── svg.edges.def
│   │   ├── svg.hovers.def
│   │   ├── svg.labels.def
│   │   ├── svg.nodes.def
│   │   └── svg.utils
│   ├── renderers.webgl       - render using webgl
│   └── webgl                 - webgl specific renderers
│       ├── webgl.edges.arrow
│       ├── webgl.edges.def
│       ├── webgl.edges.fast
│       ├── webgl.nodes.def
│       └── webgl.nodes.fast
├── core                     - sigma lifecycle, renderers and 
|                              camera management
├── export                   - export module for require.js
├── settings                 - default settings
└── utils
    ├── polyfills            - polyfill requestAnimationFrame and bind
    └── utils                - many small useful functions
```

## What's going on during a .refresh() ?

1. call the middlewares for each cameras
   - if autorescale: scale the graph to fit the canvas and be centered
   - else just copy the values to the camera prefix
- re-index quadtree of the nodes and edges (if `skipIndexation` is false)
- call each renderers (canvas, webgl, svg,.. + specific camera) *- example with canvas renderer*
   1. `applyView`: apply camera tranform to nodes (to specific prefixes like 'cam2:x')
   - clear scene
   - draw edges (if `batchEdgesDrawing` is `true`, draw them by batches separated by a small timeout)
   - draw nodes
   - dispatch `render` event: using by plugins like halo or glyphs

## What's going on during a `graph.read(g)` ?

1. Every node is added with `graph.addNode` and the edges with `graph.addEdge`
- for `addNode`, it cleans the node property and add it to:
    - the indexes: `inNeighborsIndex[id]`, `outNeighborsIndex[id]`, `allNeighborsIndex[id]`, `inNeighborsCount[id]`,` `outNeighborsCount[id]`,`allNeighborsCount[id]`,`nodesIndex[id]`
    - the nodes array: `nodesArray`
- and it's similar for `addEdge`