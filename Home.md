# **_`welcome to our final project `_**

_The main goal of this project is to create directed weighted graph with some methods that we can use in our graph on python._

## there are three part in the project:

in the first part we need to create a directed weighted graph, we going to represent node and edge , and need to use in the interfaces that we have to the project .
 here we can do some things:
*  create graph
*  add some nodes
*  add edge
*  remove edge
*  remove node 
* get the neighbors from/to node.

in the second part we are creating algorithm class that called GraphAlgo which initiate the graph and can do list of algorithm:
* shortestPath
* connectedComponent
* save and load to\from json
* plot graph

in the third part 
create comparison between the previous project EX2 in Java to this project in Python, we need to compare the run time all of the algorithm for a some  graph we get and keep the result in table, we also create the comparison with networkx library python .
 
## the algorithms we used
**in the shortest_path** we use in Dijkstra's algorithm
Dijkstra's algorithm is an algorithm for finding the shortest paths between nodes in a graph.
With Dijkstra's Algorithm, you can find the shortest path between nodes in a graph. Particularly, you can find the shortest path from a node (called the "source node") to all other nodes in the graph.
At every step of the algorithm, we find a vertex which is in the other set (set of not yet included) and has a minimum distance from the source.
This algorithm uses the weights of the edges to find the path that minimizes the total distance (weight) between the source node and all other nodes.

### Basics of Dijkstra's Algorithm
* Dijkstra's Algorithm basically starts at the node that you choose (the source node) and it analyzes the graph to find the shortest path between that node and all the other nodes in the graph.
* The algorithm keeps track of the currently known shortest distance from each node to the source node and it updates these values if it finds a shorter path.
* Once the algorithm has found the shortest path between the source node and another node, that node is marked as "visited" and added to the path.
* The process continues until all the nodes in the graph have been added to the path. This way, we have a path that connects the source node to all other nodes following the shortest path possible to reach each node.

![download](https://user-images.githubusercontent.com/74146562/104129213-8786c400-5374-11eb-8780-462a08878276.png)
 

**in the connected_component** we use in tarjan algorithm.  The algorithm takes a directed graph as input, and produces a partition of the graph's vertices into the graph's strongly connected components. Each vertex of the graph appears in exactly one of the strongly connected components. Any vertex that is not on a directed cycle forms a strongly connected component all by itself: for example, a vertex whose in-degree or out-degree is 0, or any vertex of an acyclic graph.
### The basic idea of the algorithm is this:
 a depth-first search (DFS) begins from an arbitrary start node (and subsequent depth-first searches are conducted on any nodes that have not yet been found). As usual with depth-first search, the search visits every node of the graph exactly once, declining to revisit any node that has already been visited. 

**Save to Json**
The function generate Json file from the graph and export the .txt new file to the project file, the json will contain all the edges in array and after that all the nodes in array.

**Load to Json**
The function get the name of the file and create path to the file that need to be in the project file, in order to read the json we create desrializeble function that know how to read Json object and to load thia into graph. The function also check if the graph is null .

## comparing algorithm
here, we compare  between  the algorithms we used in our project to the same algorithms we used in java in EX2 project, and also to the build-in python library for graphs - 'networkx'. The  comparison has two important things - intactness and run-time. In the 'intactness' we compare the outputs of the different algorithms in python, java, and networkx, and make sure they all give the same output, and in the 'run-time'  we need to run the algorithms on different graphs, and compare the time the algorithm has to finish its work.