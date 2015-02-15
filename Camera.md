A default camera is provided by Sigma. You may set multiple cameras and bind them to renderers. See the [[Public API]] to learn more.

The [sigma.misc.animation.camera](https://github.com/Linkurious/linkurious.js/blob/linkurious-version/src/misc/sigma.misc.animation.js#L47) method provides basic features to manipulate a specified camera:

### Move to the specified coordinates

Set camera to the coordinates {x:100px, y:100px}:

```js
sigma.misc.animation.camera(sigmaInstance.camera, { x:100, y:100 });
```

### Move to a specified node

```js
var n = sigmaInstance.graph.nodes('n0');

sigma.misc.animation.camera(
  sigmaInstance.camera, 
  {
    x: n[s.camera.readPrefix + 'x'], 
    y: n[s.camera.readPrefix + 'y'],
    ratio: 1
  }, 
  { duration: sigmaInstance.settings('animationsTime') }
);
```

### Rotate the camera

Rotate the camera to 180 degrees:

```js
sigma.misc.animation.camera(sigmaInstance.camera, { angle:180 });
```

### Zoom in and out

```js
var cam = sigmaInstance.camera;

// Zoom out - single frame :
cam.goTo({
  ratio: cam.ratio * cam.settings('zoomingRatio')
});

// Zoom in - single frame :
cam.goTo({
  ratio: cam.ratio / cam.settings('zoomingRatio')
});

// Zoom out - animation :
sigma.misc.animation.camera(cam, {
  ratio: cam.ratio * cam.settings('zoomingRatio')
}, {
  duration: sigmaInstance.settings('animationsTime')
});

// Zoom in - animation :
sigma.misc.animation.camera(cam, {
  ratio: cam.ratio / cam.settings('zoomingRatio')
}, {
  duration: sigmaInstance.settings('animationsTime')
});
```


### Reset camera


```js
sigma.misc.animation.camera(
  sigmaInstance.camera, 
  {
    x: 0, 
    y: 0,
    ratio: 1
  }, 
  { duration: sigmaInstance.settings('animationsTime') }
);
```
