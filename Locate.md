Locate nodes and edges in the visualization by animating the camera to move above the specified elements.

[Learn the API here.](https://github.com/Linkurious/linkurious.js/tree/linkurious-version/plugins/sigma.plugins.locate)

#### How to adjust the camera for the nodes to fit the canvas?

If the sigma setting "autoScale" is "true", please use:

```js
sigmaInstance.camera.goTo({
    x: 0,
    y: 0,
    angle: 0,
    ratio: 1
});
```

Otherwise, please use the ".center()" method of the plugin.