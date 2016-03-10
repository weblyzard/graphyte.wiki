<a href='#graph_clear' name='graph_clear'>#</a> graph.**clear**()

Removes all vertices and their edges from the graph. Please note that the graph needs to be restarted to update their corresponding DOM elements:

```javascript
» graph.count();
4
» graph.clear();
» graph.count();
0
» d3.selectAll('.vertex')[0].length;
4
» graph.start();
» d3.selectAll('.vertex')[0].length;
0
```

<a href='#graph_root' name='graph_root'>#</a> graph.**root**(_[vertex]_)

Setter and getter method for the root vertex.

Without the optional argument this method defines a vertex as root of the graph.

If the vertex specification defines a vertex already defined in the graph, it will become the new root vertex. Otherwise, the vertex is added to the graph.

There can be only one root vertex at any time. Any subsequent call redefines both, the current root vertex (i.e. turns it back into a generic vertex) and the new root vertex.

The root vertex always appears fixed as well as horizontally and vertically centered in the graph.

```javascript
» graph.root({id: 'foo'});
» graph.root();
"<Vertex graph-vertex-foo: 0 incoming, 0 outgoing>"
```

<a href='#graph_reduce' name='graph_reduce'>#</a> graph.**reduce**(_[degree]_)

Removes vertices from the graph according to their all-degree.

```javascript
// Removes all vertices not connected with any other vertex (singletons)
» graph.reduce();
// Removes all singleton vertices or vertices connected with only one other vertex
» graph.reduce(1);
// Removes all singleton vertices or vertices connected with less than 4 other vertices
» graph.reduce(3);
```

<a href='#graph_size' name='graph_size'>#</a> graph.**size**(_[[width, height]]_)

This method either returns the graph’s current width and height as array or updates it with new values, similar to D3’s `force.size()` method.

<a href='#graph_center' name='graph_center'>#</a> graph.**center**()

Returns the current center of the graph.

```javascript
» graph.center();
{
  x: 400,
  y: 300
}
```

<a href='#graph_select' name='graph_select'>#</a> graph.**select**(vertex)

Returns the D3 object for a given vertex.

```javascript
» d3element = graph.select(graph.root());
» d3element.node();
<g class="vertex enter root" id="graph-vertex-1" transform="translate(400,300)rotate(0)skewX(0)scale(1,1)">…</g>
```

<a href='#graph_start' name='graph_start'>#</a> graph.**start**()

Starts the graph and all its layouts.

<a href='#graph_stop' name='graph_stop'>#</a> graph.**stop**()

Stops the graph and all its layouts.

<a href='#graph_freeze' name='graph_freeze'>#</a> graph.**freeze**()

Freezes the graph, i.e. the `fixed` property of all vertices is set to true.

<a href='#graph_eventHandler' name='graph_eventHandler'>#</a> graph.**eventHandler**()

The graph’s event handler is called for the following event types:

- click
- dblclick
- mousedown
- mouseout
- mouseover
- mouseup

In a simple incarnation such a function could look like this:

```javascript
function (event, target) {
  if (target.type === 'edge' && event.type === 'click') {
    console.log('edge %s was clicked.', edge.name);
  }
}
```

The `event` argument is a D3 event.

For a more specific approach towards handling events, vertices and edges can be fitted with individual event handlers.

<a href='#graph_data' name='graph_data'>#</a> graph.**data**()

An object container for arbitrary data.

```javascript
» graph.data('foo', 'bar');
» console.log(graph.data('foo'));
"bar"
```

<a href='#on' name='graph_on'>#</a> graph.**on**(eventName, handlerFunction)

The handler method for events dispatched by the graph during the start-refresh-stop lifecycle.

Correspondingly, the handler names are `start`, `stop` and `refresh`.

```javascript
» graph.on('refresh', function() {
↩   if (graph.alpha < 0.05) {
↩     graph.stop();
↩   }
↩ });
```

<a href='#graph_import' name='graph_import'>#</a> graph.**import**()

Imports vertices and edges from a text-based format. Current supported formats are GraphViz’s _dot_ and Pajek.

```javascript
» graph.import('strict digraph { Foo Bar Foo -> Bar}', 'dot');
» console.log(graph.count());
2
```

<a href='#graph_debug' name='graph_debug'>#</a> graph.**debug**(_[boolean]_)

En/disables debug mode or returns the current setting of the debug mode.

```javascript
» graph.debug();
false
» graph.debug(true);
» graph.debug();
true
```

With enabled debug mode additional visual aid is added to the graph, e.g. bounding boxes.

<a href='#debug_element' name='debug_element'>#</a> debug.**element**

Returns the SVG element used in debug mode for adding visual aid.

<a href='#graph_toString' name='graph_toString'>#</a> graph.**toString**()

Returns a textual representation of the graph.

```javascript
» graph.toString();
"[Graph: 800x600, 42 vertices]"
```
