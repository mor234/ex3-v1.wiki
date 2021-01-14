this class implement directed weighted graph data structure that contains several nodes (vertex) with edges between them.
the nodes represented as dictinary containing node data, the key is the id, and a dictionary of edges, the key is a tuple of the source and dest, and the value is the weight of the edge.
The class that is used for representing nodes in the graph called NodeData, NodeData is a node object class.
NodeData represents a node in a graph and each node has key.

**NodeData have:**

* The id - every vertex had it's id number. 
* postion- location of the node
* tag- the number of last id ( used in the algorithm)
* self.out_edge_nodes- a dictionary containing data about edges coming out of every node.
* self.in_edge_nodes- a dictionary containing data about edges coming from other nodes to current node.
*  repr- a methods that representing the node and allows to print the node tag 
* visited and is_part_of_scc - use in graph algorithms 

**The Digraph has a lot of methods functions:**

* add  node 
* remove node
* add edge -  between two nodes
* removing  edge - between two nodes
* return a dictionary of all the nodes in the graph
* return a dictionary of all the nodes connected to into node_id
* return a dictionary of all the nodes connected from node_id
* return the number of changes in the graph 
* return the sum of nodes 
* return the sum of edges



| Function  | Explanation |
| ------------- | ------------- |
|   v_size()   |  Return the amount of nodes in the graph.    |
|    e_size()  |    Return the amount of edges in the graph.  |
|   get_all_v   |   Return all the nodes in the graph.   |
|    all_in_edges_of_node  |   Return all the edges that enter into a one node.   |
|    all_out_edges_of_node | Return all the edges that get out from one node.    |
|   get_mc   | return the amount of changes the graph had  |
|    add_edge  |  Add  edges to the graph, a collection of all nodes.    |
|     add_node |   Add nodes to the graph, a collection edges from node.  |
|     remove_node |  Deletes a specific node from the graph   |
|    remove_edge  | Deletes an edge between two nodes OF the graph     |