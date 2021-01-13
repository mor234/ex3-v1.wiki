# **_`welcome to our final project `_**
# Directed weighted graph implementation in python

_The main goal of this project is to create directed weighted graph with some methods that we can use in our graph on python._

## There are three part in the project:

1. Directed-Weighted Graph
1. Algorithms and Visuals
1. Comparative results

## The first part of the project 
in the first part we need to create a directed weighted graph, we going to represent the classes of NodeData which represents a node in the graph and Digraph which represents a Directed-Weighted Graph by using the interface we have to our project in Python .

 here we can do some things:
*  create graph
*  add some nodes
*  add edge
*  remove edge
*  remove node 
* get the neighbors from/to node.

we also implemented test for this class.

## The second part of the project
in the second part we are creating algorithm class that called GraphAlgo which initiate the graph and its is used in order to run four main methods.

* Shortest Path- Finds the shortest path from source node to the dest node, while cosidering the problem of weighted edges between nodes. we use Dijkstra's algorithm to solve that.
* Connected Component- finds and returns the strongly connected component of a specific node and all strongly connected components ןn the same way, in the given graph. here we need to use in Tarjan's strongly connected components algorithm .
* Save  to json - The function generate Json file from the graph and export the .txt new file to the project file, the json will contain all the edges in array and after that all the nodes in array.
* Load from json - The function get the name of the file and create path to the file that need to be in the project file, in order to read the json we create desrializeble function that know how to read Json object and to load thia into graph. The function also check if the graph is null .
* plot graph- drawing the graph by  using matplotlib to do that.
 
we also implemented test for this class.
## Plot Example:  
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

### **In the connected_component** we use in tarjan algorithm. 
Finds and returns the strongly connected components, in a given graph.

 The algorithm takes a directed graph as input, and produces a partition of the graph's vertices into the graph's strongly connected components. Each vertex of the graph appears in exactly one of the strongly connected components. Any vertex that is not on a directed cycle forms a strongly connected component all by itself: for example, a vertex whose in-degree or out-degree is 0, or any vertex of an acyclic graph.
 
### The basic idea of the algorithm is this:
First depth search (DFS) starts from a node that receives from the isConnected function (passes over nodedata) the nodes are located on a stack in the order of their visit. When the first depth search recursively visits the at node and its descendants, those nodes do not necessarily suck out of the pile when this recursive call returns. The essential unchanging characteristic is that a node remains in a stack after its visit if and only if there is a path in the input graph from it to any node earlier in the stack. In other words, in DFS a junction is removed from the stack only after crossing all of its connected paths. When the DFS goes back it will remove the nodes in a single path and return to the root to start a new path.

At the end of the conversation that criticizes at and his descendants, we know if at itself has a path to each node earlier in the stack. If so, the call repeats, leaving the at in the stack to keep the variable. If not, then at must be the root of its strongly connected component, consisting of at along with later nodes in a stack of at (such nodes have paths back to at, but not to any previous node, because if they had paths to previous nodes So at will also have paths to previous nodes and that's a lie). The connected component rooted in at node from the stack and is returned, retaining the variable again


![103768091-824f0f80-502a-11eb-8643-64008da028d4](https://user-images.githubusercontent.com/74146562/104132672-8a3ee480-5387-11eb-92d4-02abb3196fef.gif)

## The third part
for this part we create comparison between the previous project EX2 in Java to this project in Python it called CompareAndRunTimeTesting. we need to compare the run time all of the algorithm for a some  graph we get and keep the result in table, we also create the comparison with networkx library python .
 
The  comparison its  between  the algorithms we used in our project in Python to the same algorithms we used in java in EX2 project, and also to the build-in python library for graphs - 'networkx'. The  comparison has two important things - intactness and run-time. In the 'intactness' we compare the outputs of the different algorithms in python, java, and networkx, and make sure they all give the same output, and in the 'run-time'  we need to run the algorithms on different graphs, and compare the time of the algorithm  to finish its work.