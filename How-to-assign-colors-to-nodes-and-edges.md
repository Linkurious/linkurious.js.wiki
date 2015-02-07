### Set new color

Color is a *string* formatted as RGB or RGBA and stored as a key in node and edge objects, e.g. for a node:

```js
var n = sigmaInstance.graph.nodes('n1');
// n = { id:'n1', color:'#ccc' }
```

You can assign a new size by setting its value:

```js
n.color = '#000';
```

### Apply colors

The display won't be refreshed until you call the following method:

```js
sigmaInstance.refresh({ skipIndexation: true });
```

The `skipIndexation` parameter is optional but highly recommended. The `refresh` indeed triggers the spatial indexing of nodes and edges (depending on your settings), which is a slow operation. Because the position of nodes and edges has not changed, the current spatial index is still relevant.

### Sigma settings

If no color is set on the nodes objects, the `defaultNodeColor` is applied:

 * **defaultNodeColor**
   * type: *string*
   * default value: `"#000"`

If no color is set on the edges objects, the `defaultEdgeColor` is applied:

 * **defaultEdgeColor**
   * type: *string*
   * default value: `"#000"`

Edges may take the color of their source node or target node using the `edgeColor` setting:

 * **edgeColor**
   * Indicates how to choose the edges color. Available values: `"source"`, `"target"`, `"default"`
   * type: *string*
   * default value: `"source"`
