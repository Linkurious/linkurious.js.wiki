Sigma is extensible by plugins. Some are already available in the main repository to read some popular graph file formats, or to run complex layout algorithms, for instance.

## Namespace

Sigma plugins are namespaced `sigma.plugins` by default, such as `sigma.plugins.animate`. We recommend to use the following convention:

* `sigma.algorithms`: graph algorithms (HITS, shortest path, ...)
* `sigma.exporters`: graph file export
* `sigma.helpers`: utility functions not provided by default Sigma APIs
* `sigma.layout`: layout algorithms
* `sigma.parsers`: graph file import
* `sigma.plugins` (*default*)
* `sigma.renderers`: add new renderers or extend existing renderers