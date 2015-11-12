# Vertices

Adding a vertex to the graph is straightforward:

<a href='#graph_add' name='graph_add'>#</a> graph.**add**(vertex)

The required argument `vertex` must be an object defining optional properties. 

On addition of a vertex to a graph the following property names are predefined and become assigned to the `vertex` object by default:

- fixed – `true` if the vertex cannot be moved by either algorithmic calculation or user interaction, `false` otherwise
- graph - a reference to the graph the vertex belongs to
- level – the distance to the last vertex with an incoming connection
- name – an arbitrary string displayed as label of the vertex
- predecessors – the list of vertices connected to this vertex by incoming edges
- root – `true` if the vertex should be used as the root vertex, `false` otherwise
- size – the size of the vertex (currently the radius of a circle)
- style – an object defining the style of the SVG element
- successors – the list of vertices connected to this vertex by outgoing edges
- type – always the string `'vertex'`


```javascript
» vertex = {};
» graph.add(vertex);
» console.log(vertex);
{
  bbox: function (),
  data: {},
  eventHandler: function (),
  fixed: false,
  level: 0
  name: "graph-vertex-1",
  predecessors: Array[0],
  root: false,
  shape: function (),
  size: 3,
  style: {},
  successors: Array[0],
  toString: function (),
  type: "vertex"
}
» vertex2 = {id: 'foo', size: 5};
» graph.add(vertex2);
» console.log(vertex2.id);
"foo"
» console.log(vertex2.size);
5
```

Also note that additional layouts might add even more property names (e.g. the D3 force layout).

<a href='#graph_vertices' name='graph_vertices'>#</a> graph.**vertices**(_[vertices]_)

Without the optional argument this method returns the current list of vertices available in the graph.

```javascript
» graph.add({id: 'foo'})
↩   .add({id: 'bar'});
» vertices = graph.vertices();
» console.log(vertices.length);
2
» console.log(vertices[0].toString());
"<Vertex graph-vertex-foo: 0 outgoing, 0 incoming>"
```

With the `vertices` argument being a list of vertices the method replaces all existing vertices in the graph with those from the list. Each vertex is going to be initialized as when using `graph.add()` accordingly.

```javascript
» console.log(graph.vertices().length);
5
» vertex1 = {id: 'foo'};
» vertex2 = {id: 'bar'};
» vertex3 = {id: 'foobar'};
» graph.vertices([vertex1, vertex2, vertex3]);
» console.log(graph.vertices().length);
3
```

<a href='#graph_get' name='graph_get'>#</a> graph.<b>get</b>(spec)

Retrieves the vertex described by the argument `spec`.

```javascript
» vertex = graph.get({id: 'foo'});
» console.log(vertex.toString());
"[Vertex Foo: 15 outgoing, 27 incoming]"
```

<a href='#graph_remove' name='graph_remove'>#</a> graph.**remove**(vertex)

This method reverses the additon of a vertex. Any edge connecting this very vertex to any other vertex is going to be removed as well.

```javascript
» console.log(graph.count());
3
» console.log(graph.edges().length);
2
» graph.remove({id: 'foo'});
» console.log(graph.count());
2
» console.log(graph.edges().length);
1
```

<a href='#graph_arrows' name='graph_arrows'>#</a> graph.**arrows**(_[boolean]_)

If the argument is set to `true` arrow markers are added at the incoming end of each edge, if set to `false` no arrows are displayed.

Without an argument this method returns the current state of arrow markers being displayed.

<a href='#vertex_shape' name='vertex_shape'>#</a> vertex.**shape**()

Returns the SVG element used for the vertex (currently always `<circle>`).

```javascript
» console.log(vertex.shape());
<circle></circle>
```

<a href='#vertex_bbox' name='vertex_bbox'>#</a> vertex.**bbox**()

Returns the dimensions, center position of the vertex’ bounding box.

```javascript
» console.log(vertex.bbox());
{
  bottom: 303,
  cx: 400,
  cy: 300,
  height: 6,
  left: 397,
  right: 403,
  top: 297,
  width: 6  
}
```

<a href='#vertex_toString' name='vertex_toString'>#</a> vertex.**toString**()

Returns a string representation of the vertex.

```javascript
» console.log(vertex.toString());
"[Vertex graph-vertex-foo: 17 outgoing, 25 incoming]"
```

## Events

Each vertex is assigned the graph’s event handler by default which is called for the following event types:

- click
- dblclick
- mousedown
- mouseout
- mouseover
- mouseup

In a simple incarnation such a function could look like this:

```javascript
vertex.eventHandler = function (event, vertex) {
  if (event.type === 'click') {
    console.log('vertex %s was clicked.', vertex.name);
  }
}
```

The `event` argument is a D3 event.

For a more generic approach towards handling events, the <a href='Graph#graph_eventHandler'>graph.eventHandler</a> method can be used.
