Layouts position nodes in the visualisation space. 

You may request more layout algorithms by [opening an issue](https://github.com/Linkurious/linkurious.js/issues).

## ForceAtlas2

The force-based layout called **ForceAtlas2** is available as a web worker for very fast computation. Linkurious has added the options to run on background and to stop automatically when an optimal nodes position is reached.

[Learn the API here.](https://github.com/Linkurious/linkurious.js/tree/linkurious-version/plugins/sigma.layout.forceAtlas2)

#### Toy example

![forceatlas1](https://github.com/Linkurious/linkurious.js/wiki/media/forceatlas1.gif)

See the [example code](https://github.com/Linkurious/linkurious.js/blob/linkurious-version/examples/force-graph-community.html).

#### Real-world example

Dataset of 1700 nodes and 6700 edges:

![layout-arctic](https://github.com/Linkurious/linkurious.js/wiki/media/layout-arctic.gif)

See the [example code](https://github.com/Linkurious/linkurious.js/blob/linkurious-version/examples/force-graph-arctic.html).

## Fruchterman-Reingold

This layout is a classic, since 1991! It is efficient for small graphs of less than 500 nodes.

[Learn the API here.](https://github.com/Linkurious/linkurious.js/tree/linkurious-version/plugins/sigma.layout.fruchtermanReingold)