Sigma's public API
==================

The object `sigma` is at the same time the constructor and the package containing every sigma related objects, classes and functions.

## Constructor

Basically, sigma must be initialized with a configuration object as argument. Almost everything recognized in this object can be updated after instanciation with the provided public methods. But there are some shortcuts that are recognized by the constructor to simplify the most common use cases:

 * If no parameter is given to the constructor, the instance will be created without any renderer or camera. It will just instanciate the graph, and other modules will have to be instanciated through the public methods, like "addRenderer" etc:

````javascript
var s0 = new sigma();
s0.addRenderer({
  type: 'canvas',
  container: 'my-container-id'
});
````

 * In most of the cases, sigma will simply be used with the default renderer. Then, since the only required parameter is the DOM container, there are some simpler way to call the constructor. The four following calls do the exact same things:

````javascript
var s1 = new sigma('my-container-id');
var s2 = new sigma(document.getElementById('my-container-id'));
var s3 = new sigma({
  container: document.getElementById('my-container-id')
});
var s4 = new sigma({
  renderers: [{
    container: document.getElementById('my-container-id')
  }]
});
````
