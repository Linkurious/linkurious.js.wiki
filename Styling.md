Many visual variables are available through the [renderers](Rendering). Manage style configurations and color palettes with the [designer](https://github.com/Linkurious/sigma.js/tree/linkurious-version/plugins/sigma.plugins.designer) plugin.


### Nodes

#### Shapes

#### Colors

Set `node.color` with an hexadecimal value to set the color of a node.

#### Pie charts

The plugin [`sigma.renderers.linkurious`](https://github.com/Linkurious/sigma.js/tree/linkurious-version/plugins/sigma.renderers.linkurious) can display node colors as pie charts.

![Pie charts](https://github.com/Linkurious/sigma.js/wiki/media/node-pie-charts.png)

Set `node.colors` as an array of hexadecimal values. For instance:

```js
{
    id: 'n0',
    colors: ["#ECD078","#D95B43","#C02942","#542437","#53777A"]
}
```

See the [example file](https://github.com/Linkurious/sigma.js/blob/linkurious-version/examples/renderers-linkurious-pie-charts.html) to display pie charts on nodes.

#### Icons

### Edges

#### Shapes

Set the `type` key of edges to assign shapes. Sigma provides the following edge shapes: `line` (default), `arrow`, `curve`, `curvedArrow`:

![Lines](https://github.com/Linkurious/sigma.js/wiki/media/lines.png)
![Arrows](https://github.com/Linkurious/sigma.js/wiki/media/arrows.png)
![Curves](https://github.com/Linkurious/sigma.js/wiki/media/curves.png)
![Curved Arrows](https://github.com/Linkurious/sigma.js/wiki/media/curved-arrows.png)

Self-loops are supported:

![Self Loops](https://github.com/Linkurious/sigma.js/wiki/media/self-loop.png)

More shapes are provided by the [`sigma.renderers.customShapes`](https://github.com/Linkurious/sigma.js/tree/linkurious-version/plugins/sigma.renderers.customShapes) plugin.

#### Colors

Set `edge.color` with an hexadecimal value to set the color of a edge.
