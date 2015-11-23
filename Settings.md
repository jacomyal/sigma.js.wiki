## Settings in Sigma

The configuration system in Sigma closely resembles the prototyping system found in JavaScript:  
1. Each module in Sigma - renderers, controllers, graphs, anything that inherits from `sigma.classes.configurable` - can have a settings object with one or more keys (often instantiated within its constructors). When a function calls for a particular setting, it will request the setting from this key first.  
2. If the module does not have its own settings object or the key is not found on it, it will then turn to the settings object on the `sigma` instance that is hosting it.  
3. If the settings object on the `sigma` instance does not have it, it will finally turn to the global settings stored in the `sigma.settings` object, which are instantiated to their default values in `sigma.settings.js`. You can modify this object directly to affect all instances of `sigma` in your application.  

## Available settings list

Here is an exhaustive list of every settings that are recognized by default by the different sigma's core components:

### Graph settings

| Property | Type | Default Value | Description |
| -------- | ---- | ------------- | ----------- |
| **clone** | `Boolean` | `true` | If `true`, the objects used to instantiate nodes and edges will be shallow-copied to the graph. If `false`, the same objects will be used (allowing you to maintain reference to them). |
| **immutable** | `Boolean` | `true` | If `true`, the critical properties of nodes and edges (`id`, `source`, and `target`, as applicable) will be set as immutable. |
| **verbose** | `Boolean` | `true` | If `true`, Sigma will log its errors and warnings. |

### Renderers settings

Note: To change the background of sigma, you have to change the CSS rules of the container. Since the different layers are transparent (except of the drawn elements), the background of the container is the actual background of your display.

For everything else, here are the available settings:

| Property | Type | Default Value | Description |
| -------- | ---- | ------------- | ----------- |
| **defaultNodeType** | `String` | `"def"` | Indicates the default value of the `type` property on nodes that do not specify it, and thus the sub-renderer that will be invoked to draw them. |
| **defaultEdgeType** | `String` | `"def"` | The default value on the `type` property of edges that do not specify it |
| **defaultLabelColor** | `String` | `"#000"` | The default color of node labels |
| **defaultEdgeColor** | `String` | `#000` | The default color of edges when **edgeColor** is set to `"default"` |
| **defaultNodeColor** | `String` | `#000` | The default color of nodes |
| **defaultLabelSize** | `String` | `14` | The default size of text used to draw node labels |
| **edgeColor** | `String` | `"source"` | When no `color` property is defined on the edge, determines how to determine the color. `"source"` and `"target"` use that node's color, respectively, while `"default"` just uses the **defaultEdgeColor** setting. |
 * **minArrowSize**
   * Defines the minimal edge's arrow display size.
   * type: *number*
   * default value: `0`
 * **font**
   * type: *string*
   * default value: `"arial"`
 * **fontStyle**
   * type: *string*
   * default value: `""`
   * example: `"bold"`
 * **labelColor**
   * Indicates how to choose the labels color. Available values: `"node"`, `"default"`
   * type: *string*
   * default value: `"default"`
 * **labelSize**
   * Indicates how to choose the labels size. Available values: `"fixed"`, `"proportional"`
   * type: *string*
   * default value: `"fixed"`
 * **labelSizeRatio**
   * The ratio between the font size of the label and the node size.
   * type: *string*
   * default value: `1`
 * **labelThreshold**
   * The minimum size a node must have to see its label displayed.
   * type: *number*
   * default value: `8`
 * **webglOversamplingRatio**
   * The oversampling factor used in WebGL renderer.
   * type: *number*
   * default value: `2`

The following settings are dedicated to customize the appearance of hovered nodes:

 * **borderSize**
   * The size of the border of hovered nodes.
   * type: *number*
   * default value: `0`
 * **defaultNodeBorderColor**
   * The default hovered node border's color.
   * type: *number*
   * default value: `"#000"`
 * **hoverFont**
   * The hovered node's label font. If an empty string, will heritate the "font" value.
   * type: *number*
   * default value: `""`
 * **hoverFontStyle**
   * example: 'bold'
   * type: *string*
   * default value: `""`
 * **labelHoverShadow**
   * Indicates how to choose the hovered nodes shadow color. Available values: `"node"`, `"default"`
   * type: *string*
   * default value: `"default"`
 * **labelHoverShadowColor**
   * type: *string*
   * default value: `"#000"`
 * **nodeHoverColor**
   * Indicates how to choose the hovered nodes color. Available values: `"node"`, `"default"`
   * type: *string*
   * default value: `"node"`
 * **defaultNodeHoverColor**
   * type: *string*
   * default value: `"#000"`
 * **labelHoverBGColor**
   * Indicates how to choose the hovered nodes background color. Available values: `"node"`, `"default"`
   * type: *string*
   * default value: `"default"`
 * **defaultHoverLabelBGColor**
   * type: *string*
   * default value: `"#fff"`
 * **labelHoverColor**
   * Indicates how to choose the hovered labels color. Available values: `"node"`, `"default"`
   * type: *string*
   * default value: `"default"`
 * **defaultLabelHoverColor**
   * type: *string*
   * default value: `"#000"`
 * **singleHover**
   * If true, then only one node can be hovered at a time.
   * type: *boolean*
   * default value: `false`

The following settings are dedicated to customize the appearance of hovered edges:

 * **edgeHoverColor**
   * Indicates how to choose the edges hover color. Available values: `"edge"`, `"default"`
   * type: *string*
   * default value: `"edge"`
 * **edgeHoverSizeRatio**
   * The size multiplicator of hovered edges.
   * type: *number*
   * default value: `1`
 * **defaultEdgeHoverColor**
   * type: *string*
   * default value: `"#000"`
 * **edgeHoverExtremities**
   * Indicates if the edge extremities must be hovered when the edge is hovered.
   * type: *boolean*
   * default value: `false`

The following flags make possible to keep edges, labels and / or nodes to be drawn:

 * **drawLabels**
   * Determines wether or not the node labels should be drawn.
   * type: *boolean*
   * default value: `true`
 * **drawEdgeLabels**
   * Determines wether or not the edge labels should be drawn.
   * type: *boolean*
   * default value: `true`
 * **drawEdges**
   * Determines wether or not the edges should be drawn.
   * type: *boolean*
   * default value: `true`
 * **drawNodes**
   * Determines wether or not the nodes should be drawn.
   * type: *boolean*
   * default value: `true`

A simple way to make sigma's manipulation way more fluid is to batch edges rendering. Also, keeping edges to be rendered when the scene is moved or dragged. The following settings are dedicated to deal with these questions:

 * **batchEdgesDrawing**
   * Indicates if the edges must be drawn in several frames or in one frame, as the nodes and labels are drawn.
   * type: *boolean*
   * default value: `false`
 * **hideEdgesOnMove**
   * Indicates if the edges must be hidden during dragging and animations.
   * type: *boolean*
   * default value: `false`
 * **canvasEdgesBatchSize**
   * The number of edges to draw per batch in the Canvas renderer when the setting **"batchEdgesDrawing"** is true.
   * type: *number*
   * default value: `500`
 * **webglEdgesBatchSize**
   * The number of edges to draw per batch in the WebGL renderer when the setting **"batchEdgesDrawing"** is true.
   * type: *number*
   * default value: `1000`

### Rescale settings

 * **scalingMode**
   * Indicates of to scale the graph relatively to its container. Available values: `"inside"`, `"outside"`
   * type: *string*
   * default value: `"inside"`

 * **sideMargin**
   * The margin to keep around the graph.
   * type: *number*
   * default value: `0`

The following settings determine the size of the smallest and the biggest node / edges on the screen when the camera ratio is 0. This mapping makes easier to display the graph, avoiding too big nodes that take half of the screen, or too small ones that are not readable. If the min and max parameters are equals, then the minimal display size will be 0 and the maximal will be equal to the given value. And if they are both equal to 0, then there is no mapping, and the radius of the nodes will be their size.

 * **minEdgeSize**
   * type: *number*
   * default value: `0.5`
 * **maxEdgeSize**
   * type: *number*
   * default value: `1`
 * **minNodeSize**
   * type: *number*
   * default value: `1`
 * **maxNodeSize**
   * type: *number*
   * default value: `8`

### Captors settings

 * **touchEnabled**
   * Use it to enable or disable the touch support.
   * type: *boolean*
   * default value: `true`
 * **mouseEnabled**
   * Use it to enable or disable the mouse support.
   * type: *boolean*
   * default value: `true`
 * **mouseWheelEnabled**
   * Use it to enable or disable the mouse wheel support.
   * type: *boolean*
   * default value: `true`
 * **doubleClickEnabled**
   * Use it to enable or disable the zoom on double-click.
   * type: *boolean*
   * default value: `true`
 * **eventsEnabled**
   * Defined whether the internal events such as "clickNode" can be used.
   * type: *boolean*
   * default value: `true`
 * **zoomingRatio**
   * Defines by how much multiplicating the zooming level when the user zooms with the mouse-wheel.
   * type: *number*
   * default value: `1.7`
 * **doubleClickZoomingRatio**
   * Defines by how much multiplicating the zooming level when the user zooms by double clicking.
   * type: *number*
   * default value: `2.2`
 * **zoomMin**
   * The minimum zooming level.
   * type: *number*
   * default value: `0.0625` (== 1 / 16)
 * **zoomMax**
   * The maximum zooming level.
   * type: *number*
   * default value: `2`
 * **mouseZoomDuration**
   * The duration of animations following a mouse scrolling.
   * type: *number*
   * default value: `200`
 * **doubleClickZoomDuration**
   * The duration of animations following a mouse double click.
   * type: *number*
   * default value: `200`
 * **mouseInertiaDuration**
   * The duration of animations following a mouse dropping.
   * type: *number*
   * default value: `200`
 * **mouseInertiaRatio**
   * The inertia power (mouse captor).
   * type: *number*
   * default value: `3`
 * **touchInertiaDuration**
   * The duration of animations following a touch dropping.
   * type: *number*
   * default value: `200`
 * **touchInertiaRatio**
   * The inertia power (touch captor).
   * type: *number*
   * default value: `3`
 * **doubleClickTimeout**
   * The maximum time between two clicks to make it a double click.
   * type: *number*
   * default value: `300`
 * **doubleTapTimeout**
   * The maximum time between two taps to make it a double tap.
   * type: *number*
   * default value: `300`
 * **dragTimeout**
   * The maximum time of dragging to trigger inertia.
   * type: *number*
   * default value: `200`

### Global settings

 * **autoResize**
   * Determines whether the instance has to refresh itself automatically when a "resize" event is dispatched from the window object.
   * type: *boolean*
   * default value: `true`
 * **autoRescale**
   * Determines whether the "rescale" middleware has to be called automatically for each camera on refresh.
   * type: *boolean*
   * default value: `true`
 * **enableCamera**
   * If set to `false`, the camera method `goTo` will basically do nothing.
   * type: *boolean*
   * default value: `true`
 * **enableHovering**
   * If set to `false`, the nodes cannot be hovered.
   * type: *boolean*
   * default value: `true`
 * **enableEdgeHovering**
   * If set to `true`, the edges can be hovered.
   * type: *boolean*
   * default value: `false`
 * **edgeHoverPrecision**
   * The size of the area around the edges to activate hovering.
   * type: *number*
   * default value: `5`
 * **rescaleIgnoreSize**
   * If set to `true`, the rescale middleware will ignore node sizes to determine the graphs boundings.
   * type: *boolean*
   * default value: `false`
 * **skipErrors**
   * Determines if the core has to try to catch errors on rendering.
   * type: *boolean*
   * default value: `false`

### Camera settings

The power degrees applied to the nodes / edges size relatively to the zooming level. Basically:
 * `onScreenR = Math.pow(zoom, nodesPowRatio) * R`
 * `onScreenT = T / Math.pow(zoom, edgesPowRatio)`

 * **nodesPowRatio**
   * type: *number*
   * default value: `0.5`
 * **edgesPowRatio**
   * type: *number*
   * default value: `0.5`

### Animations settings

 * **animationsTime**:
   * The default animation time.
   * type: *number*
   * default value: `200`
