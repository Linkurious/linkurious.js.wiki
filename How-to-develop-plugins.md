Sigma is extensible by plugins. Some are already available in the main repository to read some popular graph file formats, or to run complex layout algorithms, for instance.

## Namespace

Sigma plugins are namespaced `sigma.plugins` by default. We recommend to use the following convention:

* `sigma.plugins` (*default*)
* `sigma.exporters`: graph file export
* `sigma.helpers`: utility functions not provided by default Sigma APIs
* `sigma.layout`: layout algorithms
* `sigma.parsers`: graph file import
* `sigma.renderers`: add new renderers or extend existing renderers
* `sigma.algorithms`: graph algorithms (HITS, shortest path, ...)