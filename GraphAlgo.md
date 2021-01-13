This class implement a number of algorithms on a directional weighted graphs.
The class contains methods that help to get information about the graph and about the nodes and edges in it.

This class contains this methods:

* init - this method initialize the graph
* getGraph - this method will return  the directed graph on which the algorithm works on.
* load - This method loads a graph from a json file, returns True if the loading was successful, False o.w.
* save - Saves the graph in JSON format to a file, return true if the save was successful, False o.w.
* init_is_part_of_scc-  init the is_part_of_scc var of each node in the graph to False
* init_tag_visited-  init the tag var of each node in the graph to float('inf'), and the visited ar of each node in the graph to False
* shortestPath - Returns the shortest path from 2 keys (node id1 to node id2) using Dijkstra's Algorithm, return the distance of the path, a list of the nodes ids that the path goes through
* connected_component - here we have 2 method : one - return a list of lists that contains all the scc (strongly connected component) in the graph
 and the second method- will return only the scc of spesific node.
* plot graph - this method will open a window that draw the graph this object holds by using matplotlib.

| Function  | Explanation |
| ------------- | ------------- |
|   get_graph   | Return the underlying graph of which the algorithm works    |
|    load_from_json  |   loads a graph from a file via Deserialization  |
|   save_to_json   |  saves a graph to a file via Serialization   |
|  shortest_path  | return the amount of changes the graph had  |
|    connected_component  | Finds the Strongly Connected Component  between given nodes, return the list of nodes in the Strongly Connected Component    |
|     connected_components |  returns a list of the shortest path  |
|    plot_graph |  Saves the graph into json format   |
