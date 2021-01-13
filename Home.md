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

## The third part
for this part we create comparison between the previous project EX2 in Java to this project in Python it called CompareAndRunTimeTesting. we need to compare the run time all of the algorithm for a some  graph we get and keep the result in table, we also create the comparison with networkx library python .
 
The  comparison its  between  the algorithms we used in our project in Python to the same algorithms we used in java in EX2 project, and also to the build-in python library for graphs - 'networkx'. The  comparison has two important things - intactness and run-time. In the 'intactness' we compare the outputs of the different algorithms in python, java, and networkx, and make sure they all give the same output, and in the 'run-time'  we need to run the algorithms on different graphs, and compare the time of the algorithm  to finish its work.