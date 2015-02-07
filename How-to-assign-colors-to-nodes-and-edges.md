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
