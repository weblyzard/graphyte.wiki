<a href='#graph_layout' id='graph_layout'>#</a> graph.**layout**(_[layout]_)

Provides means to register and access layouts currently available for the graph.

Without the argument, the collection of all available layouts is returned – the defaults are:

```javascript
» graph.layout();
{
  collision: "Graphyte Collision Detection Layout (disabled)",
  force: "Graphyte/D3 Force-Directed Layout",
  labels: ""Graphyte Collision Labels Layout",
  satellites: "Graphyte Satellites Layout (disabled)",
  zoom: "Graphyte Zoom Layout"
}
```

Using a string as single argument the method returns the layout registered with that name:

```javascript
» graph.layout('force');
"Graphyte/D3 Force-Directed Layout"
```

In these cases `graph.layout()` just acts as a shortcut for `layout.get()`.

In its most simple (and probably most useless) form a layout is created by calling the factory method in `layouts/abstract.js`:

```javascript
var layout = require('layouts/abstract');

var myLayout = function(config) {
  // Add configuration code for this layout here.
  return myLayout;
};

myLayout.toString = function() {
  return 'My first layout';
};

layout(myLayout);
```

Then, using a string and a factory function as arguments, a new layout can be registered with our method:

```javascript
» graph.layout('myLayout', myLayout);
"My first layout"
```

The same can be achieved using the `layout.set()` method.

<a href='#layout_enabled' id='layout_enabled'>#</a> layout.**enabled**()

To add a layout to the queue of processed layouts (i.e. running an internal refresh method periodically) it needs to be enabled first:

```javascript
» var layout = graph.layout('myLayout');
» console.log(layout);
"My first layout (disabled)"
» layout.enabled(true);
» console.log(layout);
"My first layout"
```

Besides the state of a layout being visible in the output of its `toString()` method (as seen above) this method can be used for boolean testing:

```javascript
» layout.enabled();
true
```

<a href='#layout_alpha' id='layout_alpha'>#</a> layout.**alpha**(vertex)

This method is called by the graph for each layout from within its own `alpha()` method to calculate the overall “heat” of the whole graph.

If your layout has no influence on the graph’s global motion you either just will not want to override this method at all, or you can simply return 0.

<a href='#layout_bbox' id='layout_bbox'>#</a> layout.**bbox**(vertex)

Define this method in a layout to return the bounding box of the elements added to the vertex’ SVG element. It is going to be called whenever `graph.bbox(vertex)` calculates the compound bounding box of all elements defining the visual appearance of the vertex.

```javascript
myLayout.bbox = function(vertex) {
  var graph = myLayout.graph();
  var myElement = graph.select(vertex).select('.myLayoutElement');
  var vertexBbox = vertex.bbox();

  var node = myElement.node();

  if (node) {
    var svgRect = node.getBBox();
    var translate = d3.transform(myElement.attr('transform')).translate;

    var bbox = {
      width: svgRect.width,
      height: svgRect.height,
      left: vertexBbox.cx + translate[0],
      top: vertexBbox.cy + translate[1]
    };

    bbox.right = bbox.left + bbox.width;
    bbox.bottom = bbox.top + bbox.height;

    return bbox;
  }
};
```

<a href='#layout_graph' id='layout_graph'>#</a> layout.**graph**()

This method is automatically added by the layout factory method in `layouts/abstract.js` and always returns the reference to the current graph. This can be used to access the graph’s properties, e.g. vertices and edges, size etc.

<a href='#layout_start' id='layout_start'>#</a> layout.**start**()

This method is called by the graph for each layout from within its own `start()` method.

<a href='#layout_stop' id='layout_stop'>#</a> layout.**stop**()

This method is called by the graph for each layout from within its own `stop()` method.

<a href='#layout_size' id='layout_size'>#</a> layout.**size**(layout, graph)

Getter method for the current width and height of the layout. Use [`graph.size()`](Control#graph_size) for setting these values for all layouts.

<a href='#layout_get' id='layout_get'>#</a> layout.**get**(_[layoutName]_)

_Please refer to the description of the `graph.layout()` method above._

<a href='#layout_set' id='layout_set'>#</a> layout.**set**(layoutName, layoutFactory)

_Please refer to the description of the `graph.layout()` method above._

<a href='#layout_stop' id='layout_stop'>#</a> layout.**stop**()

This method is called by the graph for each layout from within its own `stop()` method.

<a href='#layout_queue' id='layout_queue'>#</a> layout.**queue**()

Returns the array of currently enabled layouts.

<a href='#layout_toString' id='layout_toString'>#</a> layout.**toString**()

Override this method to label a layout as desired. (See [above](#graph_layout) for an example.)
