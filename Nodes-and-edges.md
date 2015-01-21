Nodes and edges are objects stored in `sigma.classes.graph`. See the [[Graph API]] to add and drop them from the graph.

## Nodes

Node objects must contain the following keys:

- `id` (*string* or *integer*): the node identifier
- `x` (*float*): the X coordinate of the node in the space
- `y` (*float*): the Y coordinate of the node in the space



## Edges

Edge objects must contain the following keys:

- `id` (*string* or *integer*): the edge identifier
- `source` (*string* or *integer*): the identifier of the source node
- `target` (*string* or *integer*): the identifier of the target node
