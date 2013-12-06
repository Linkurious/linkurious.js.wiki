Sigma's public API
==================

The object `sigma` is at the same time the constructor and the package containing every sigma related objects, classes and functions.

## Constructor

Basically, sigma must be initialized with a **configuration object** as argument. Almost everything recognized in this object can be updated after instanciation with the provided public methods. But there are some shortcuts that are recognized by the constructor to simplify the most common use cases:

 * If no parameter is given to the constructor, the instance will be created without any renderer or camera. It will just instanciate the graph, and other modules will have to be instanciated through the public methods, like `addRenderer` for instance:

````javascript
var s = new sigma();
s.addRenderer({
  type: 'canvas',
  container: 'my-container-id'
});
````

 * In most of the cases, sigma will simply be used with the default renderer. Then, since the only required parameter is the **DOM container**, there are some simpler way to call the constructor. The four following calls do the exact same things:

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

Here is an exhaustive list of the **parameters that are recognized in the configuration object**:

 * **id** : *string*
   * The ID of the instance. It will be generated automatically if not specified, from 0 and getting incremented at each new instance. It is possible to retrieve any instance of sigma with the static method `sigma.instances`. And finally, if sigma is instanciated with the ID of an already existing instance, it will throw an error. Finally, killing an instance with its method `kill` will effectively unreference its ID.

 * **renderers** : *array*
   * An array containing objects describing renderers.

 * **graph** : *object*
   * An object containing an array of nodes and an array of edges, to avoid having to add them by hand later. Also, if and only if a graph is given through the configuration object, the method `refresh` of the sigma instance will be called directly from the controller, to keep you from having to call it by youself. The object will be entered in the graph through the method `read` of `sigma.classes.graph`. Check the [graph documentation](Graph-API.md) for more information.

 * **settings** : *object*
   * An object containing settings that will override the default ones defined in the object `sigma.settings`, but only for **this instance**. Check the [settings documentation](Settings.md) for more information.

## Public methods

Once the sigma instance is constructed, it will provide several methods to manipulate cameras and renderers, as well as to force rendering of data processing.

TODO
