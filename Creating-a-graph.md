# DottDB Graphs
DottDB attempts to handle `undirected` and `directed` graphs. To do this, we can create a graph object with `DottGraph.new(graph_name, nodes_list, edge_list)`. 
The graph name is a string, while the `nodes_list` and `edge_list` are tuples.

## Nodes list
An entry in the nodes list is a 2-tuple containing the node label and a map of attributes. For example
```
[['node 1', %{attr1: 'attribute_1'}], ['node 2', %{attr2: 'attribute_2'}]]
```

The attributes are optional. 

## Edge list
An entry in the edge list is a 5-tuple containing the edge label, source node, destination node, attributes and type. For example
```
[["edge_1", "node_1", "node_2", %{weight: 10}, :directed], ["edge_2", "node_2", "node_1", %{weight: 10}, :directed]]
```

The attributes and type are optional. If no type is passed, it is assumed that the type of edge is `:undirected`

## Building a graph from an edge list. 
Often, you can describe a graph with just a list of edges and the nodes they connect. 