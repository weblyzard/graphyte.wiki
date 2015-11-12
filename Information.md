<a href='#graph_get' name='graph_get'>#</a> graph.**get**(spec)

Retrieves a vertex from the current graph having the required properties as defined by the method argument.

```javascript
» vertex = graph.get({id: 'foo'});
» console.log(vertex.toString());
"<Vertex graph-vertex-foo: 1 outgoing, 2 incoming>"
```

<a href='#graph_indexOf' name='graph_indexOf'>#</a> graph.**indexOf**(vertex)

Returns the current index of the vertex in the `graph.vertices()` array, -1 if the vertex is not contained in the array.

```javascript
» console.log(graph.count());
4
» vertex = graph.add({});
» console.log(graph.indexOf(vertex));
4
```

The vertex argument does not necessarily have to be a reference to an existing vertex; a simple object having the desired `id` is also working:

```javascript
» console.log(graph.indexOf({id: 'foo'}));
2
```
<a href='#graph_filter' name='graph_filter'>#</a> graph.**filter**(spec)

Returns a collection of vertices or edges, depending on the spec:

```javascript
» graph.filter({type: 'vertex'});
» graph.filter({type: 'edge'});
» graph.filter({type: 'vertex', size: 2});
```

<a href='#graph_time' name='graph_time'>#</a> graph.**time**()

Returns the date the graph was started the last time.

<a href='#graph_canvas' name='graph_canvas'>#</a> graph.**canvas**()

Returns the SVG element the graph is using as canvas, i.e. where all further SVG elements are being appended to.

<a href='#graph_contains' name='graph_contains'>#</a> graph.**contains**(vertex)

Checks whether the vertex is contained in the graph’s array of vertices. Syntactic sugar for `graph.indexOf(vertex) > -1`.

<a href='#graph_bbox' name='graph_bbox'>#</a> graph.**bbox**(_[vertex]_)

Without the optional argument this method returns the bounding box of the whole graph, i.e. the rectangle defined by the outermost top left and the outermost bottom right graph’s element.

With a given vertex as argument, the bounding box is calculated for those elements comprising the vertex only.

<a href='#graph_count' name='graph_count'>#</a> graph.**count**()

Use this method to get the number of vertices contained in the graph. (A shortcut for `graph.vertices().length`.)

<a href='#graph_center' name='graph_center'>#</a> graph.<b>center</b>()

Returns the x and y coordinates of the graph’s center position.

```javascript
» graph.width(800).height(600);
» console.log(graph.center());
{x: 400, y: 300}
```

<a href='#graph_alpha' name='graph_alpha'>#</a> graph.<b>alpha</b>()

Returns a value between 1.0 and 0.0 as measure of the current stability of the graph; i.e. if the graph’s layouts are in great movement this value is going to be closer to 1, while for a completely stable and calm graph the value equals zero.

<a href='#graph_export' name='graph_export'>#</a> graph.<b>export</b>()

Exports the vertices and edges in a text-based format. Current supported formats are GraphViz’s _dot_ and Pajek.

```javascript
» console.log(graph.export('dot'));
"strict digraph { Foo Bar Foo -> Bar}"
```

<a href='#graph_running' name='graph_running'>#</a> graph.<b>running</b>()

Returns `true` if the graph is currently running, `false` otherwise.

<a href='#graph_selection' name='graph_selection'>#</a> graph.<b>selection</b>()

Returns the D3 element(s) the graph’s SVG element is added to – which is `<body>` by default.
