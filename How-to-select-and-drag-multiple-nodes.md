

### Minimal code

```js
// Initialize sigma:
var sigmaInstance = new sigma({
  graph: g,
  renderer: {
    container: document.getElementById('graph-container'),
    type: 'canvas' // required
  },
  settings: {
    enableEdgeHovering: false,
    borderSize: 2,
    outerBorderSize: 3,
    defaultNodeBorderColor: '#fff',
    defaultNodeOuterBorderColor: 'rgb(236, 81, 72)',
    edgeHoverHighlightNodes: 'circle',
    nodeHaloColor: 'rgba(236, 81, 72, 0.2)',
    nodeHaloSize: 50,
  }
});

// Initialize the activeState plugin:
var activeState = sigma.plugins.activeState(sigmaInstance);

// Initialize the dragNodes plugin:
sigma.plugins.dragNodes(sigmaInstance, sigmaInstance.renderers[0], activeState);

// Initialize the lasso plugin:
var lasso = new sigma.plugins.lasso(sigmaInstance, sigmaInstance.renderers[0], {
  'strokeStyle': 'black',
  'lineWidth': 2,
  'fillWhileDrawing': true,
  'fillStyle': 'rgba(41, 41, 41, 0.2)',
  'cursor': 'crosshair'
});

// Enable the lasso tool right now (may be triggered anywhere in the code):
lasso.activate();

// Listen for selectedNodes event from the lasso instance:
lasso.bind('selectedNodes', function (event) {
  activeState.dropEdges();

  // nodes within the lasso area:
  var nodes = event.data;

  if (!nodes.length) activeState.dropNodes();

  // set the selected nodes as "active":
  activeState.addNodes(nodes.map(function(n) { return n.id; }));

  setTimeout(function() {
    // disable the lasso tool after a selection:
    lasso.deactivate();
    // refresh the display to see the active nodes:
    s.refresh({ skipIdexation: true });
  }, 0);
});
```

### Complete example

### Limitations

The dragNodes and lasso plugins require to be initialized on a Canvas renderer.