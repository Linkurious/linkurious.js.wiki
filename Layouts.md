Layouts position nodes in the visualisation space. 

You may request more layout algorithms by [opening an issue](https://github.com/Linkurious/linkurious.js/issues).

## ForceLink

The force-based layout called **ForceLink** is available as a web worker for very fast computation. It is derived from the **ForceAtlas2** layout. ForceLink has the options to run on background and to stop automatically when an optimal nodes position is reached.

[Learn the API here.](https://github.com/Linkurious/linkurious.js/tree/linkurious-version/plugins/sigma.layout.forceLink)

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

## Dagre (hierarchical graphs)

The [dagre layout](https://github.com/cpettitt/dagre) organises the graph using a DAG (directed acyclic graph) system, written by [Chris Pettitt](https://www.linkedin.com/in/chrismpettitt). It is especially suitable for DAGs and trees. For more information, please refer to its [Dagre's documentation](https://github.com/cpettitt/dagre/wiki).

[Learn the API here.](https://github.com/Linkurious/linkurious.js/tree/linkurious-version/plugins/sigma.layout.dagre)

![forceatlas1](https://github.com/Linkurious/linkurious.js/wiki/media/dagre.png)
