The default settings of Sigma are not optimal. The following settings make it ready for integration:

```js
setting: {
      /**
       * RENDERERS SETTINGS:
       * *******************
       */
      defaultEdgeType: 'tapered',

      // Labels:
      font: 'robotoregular',
      defaultLabelColor: '#2e2c2d',
      defaultLabelSize: 12,
      labelThreshold: 7,
      defaultEdgeLabelSize: 12,
      edgeLabelThreshold: 9,
      labelHoverShadow: '',

      // Edges:
      edgeColor: 'default',
      defaultEdgeColor: '#a9a9a9',

      // Nodes:
      defaultNodeColor: '#2e2c2d',

      // Hovered nodes:
      hoverFontStyle: 'bold',
      borderSize: 2,
      outerBorderSize: 2,
      nodeBorderColor: 'default',
      defaultNodeBorderColor: '#ffffff',
      defaultNodeOuterBorderColor: '#f65565',

      // Actve nodes and edges:
      activeFontStyle: 'bold',
      nodeActiveColor: 'node',
      defaultNodeActiveColor: '#2e2c2d',
      edgeActiveColor: 'default',
      defaultEdgeActiveColor: '#f65565',
      edgeHoverExtremities: true,

      /**
       * RESCALE SETTINGS:
       * *****************
       */
      minNodeSize: 1,
      maxNodeSize: 3,
      minEdgeSize: 1,
      maxEdgeSize: 2,

      /**
       * CAPTORS SETTINGS:
       * *****************
       */
      zoomingRatio: 1.382,
      doubleClickZoomingRatio: 1,
      zoomMin: 0.01,
      zoomMax: 2,
      doubleClickZoomDuration: 0,

      /**
       * GLOBAL SETTINGS:
       * ****************
       */
      autoRescale: ['nodeSize', 'edgeSize'],
      doubleClickEnabled: false,
      enableEdgeHovering: true,
      edgeHoverPrecision: 10,

      /**
       * CAMERA SETTINGS:
       * ****************
       */
      nodesPowRatio: 1,
      edgesPowRatio: 1,

      /**
       * ANIMATIONS SETTINGS:
       * ********************
       */
      animationsTime: 800
}
```