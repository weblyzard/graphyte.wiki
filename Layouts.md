<a href='#graph_layout' id='graph_layout'>#</a> graph.**layout**(_[layout]_)

Adds one or more layouts to the graph. Without the argument, this method returns the array of layouts already added to the graph.

```javascript
» myLayout = require('myLayout');
» graph.layout(myLayout);
» graph.layout();
["My first layout"]
```

In its most simple (and probably most useless) form a layout is created by calling the factory method in `layouts/abstract.js`:

```javascript
var makeLayout = require('layouts/abstract');

module.exports = function() {

  var myLayout = function(config) {
    // Add configuration code for this layout here.
    return myLayout;
  };

  myLayout.toString = function() {
    return 'My first layout';
  };

  return makeLayout(myLayout);
};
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

<a href='#layout_refresh' id='layout_refresh'>#</a> layout.**refresh**()

The corresponding graph calls this method in each layout from within its own `refresh()` method, triggered by a timer. _Note:_ This method might be removed in a future version to encourage asynchronous refreshing from within the layout itself, independent from the core.

<a href='#layout_start' id='layout_start'>#</a> layout.**start**()

This method is called by the graph for each layout from within its own `start()` method.

<a href='#layout_stop' id='layout_stop'>#</a> layout.**stop**()

This method is called by the graph for each layout from within its own `stop()` method.

<a href='#layout_add' id='layout_add'>#</a> layout.**add**(layout, graph)

Add one or more layouts (as array) to a graph.

<a href='#layout_size' id='layout_size'>#</a> layout.**size**(layout, graph)

Getter method for the current width and height of the layout. Use [`graph.size()`](Control#graph_size) for setting these values for all layouts.

<a href='#layout_collection' id='layout_collection'>#</a> layout.**collection**()

Returns the array of layouts added so far.

<a href='#layout_stop' id='layout_stop'>#</a> layout.**stop**()

This method is called by the graph for each layout from within its own `stop()` method.

<a href='#layout_toString' id='layout_toString'>#</a> layout.**toString**()

Override this method to label a layout as desired. (See [above](#graph_layout) for an example.)
