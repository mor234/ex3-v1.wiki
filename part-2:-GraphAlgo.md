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
]







### Plot Example:  
![graph_small](https://user-images.githubusercontent.com/74142128/104180618-14ce2500-5416-11eb-9cd2-be8fc4c14c50.png)




## The algorithms we used
### **In the shortest_path** we use in Dijkstra's algorithm
Dijkstra's algorithm is an algorithm for finding the shortest paths between nodes in a graph.
With Dijkstra's Algorithm, you can find the shortest path between nodes in a graph. Particularly, you can find the shortest path from a node (called the "source node") to all other nodes in the graph.
At every step of the algorithm, we find a vertex which is in the other set (set of not yet included) and has a minimum distance from the source.
This algorithm uses the weights of the edges to find the path that minimizes the total distance (weight) between the source node and all other nodes.

### Basics of Dijkstra's Algorithm
* Dijkstra's Algorithm basically starts at the node that you choose (the source node) and it analyzes the graph to find the shortest path between that node and all the other nodes in the graph.
* The algorithm keeps track of the currently known shortest distance from each node to the source node and it updates these values if it finds a shorter path.
* Once the algorithm has found the shortest path between the source node and another node, that node is marked as "visited" and added to the path.
* The process continues until all the nodes in the graph have been added to the path. This way, we have a path that connects the source node to all other nodes following the shortest path possible to reach each node.

![104007154-2d3d0600-51b0-11eb-8810-f781918ff473](https://user-images.githubusercontent.com/74146562/104132003-27e3e500-5383-11eb-8321-0cb96b54257c.gif)

 using by  priority queue where the shortest path is always taken.  it puts the path into a list, and returns it and the distance from node id1 to  node id2, the distance is calculated by using the weight of the edges in the path.

### **In the connected_component** we use in Depth first search (DFS) algorithm
depth search (DFS) starts with the initial node of the graph G, and then goes to deeper and deeper until we find the goal node or the node which has no children. The algorithm, then backtracks from the dead end towards the most recent node that is yet to be completely unexplored.
 
### The basic idea of the algorithm is this:
We use Depth first search (DFS) to find all the nodes their is a path from the node we recived in the function to them.
Then, we preform DFS again, but this time on the other direction of edges, and find all the nodes that their is a path from them to the node we recived in the function.
after this we have 2 lists- one off all the nodes that are reachable from the given node,
and one of all the nodes that can reach the given node.
we find all the nodes that are in both lists- and thse node are the nodes that are the connected component the given node is a part of.

### **In the connected_components** we use the connected_component algorithm
### The basic idea of the algorithm is this:
each node has a vaiable called is_part_of_scc, which we used.
we initilaised it to false in all the nodes' and then we colled to the function connected_component for each node his is_part_of_scc variable was false. 
in the function connected_component, each node that was returned as part of a list of conected componet, his  is_part_of_scc variable changed to true. 


