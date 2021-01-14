  # Project pakages and classes:
  ### Pakage: src


Class | Interface                   
------------ | -------------                    
DiGraph | GraphInterface
GraphAlgo | GraphAlgoInterface




- Node: Our implementation of a vertex in a graph.


- DiGraph: This class implements the GraphInterface and its methods, as well as several methods added for our use. 


- GraphAlgo: Implements GraphAlgoInterface  for the different methods and algorithms that would be manipulated on the DWGraph_DS.

The GraphAlgo class manipulate the graph structure for several uses. As well as using different algorithms to explore the graph 
for shortest path between two given nodes using Dijkstra's algorithm, and to check for SCC using Tarjan's strongly connected components algorithm.
    
[Tarjan's strongly connected components algorithm - WIKI](https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm)


![alt-text](https://upload.wikimedia.org/wikipedia/commons/6/60/Tarjan%27s_Algorithm_Animation.gif)
    
[Dijkstra's algorithm - WIKI](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)
   
[Dijkstra's algorithm illustration](https://www.youtube.com/watch?v=pVfj6mxhdMw&t=193s&ab_channel=ComputerScience)

****


### Digraph methods and complexity:

####The class is implemented using three key dictionaries:

* Vertices = Contains all of the vertices belonging to the graph (because there might be vertices that are not connected to other vertices yet they are still a part of the graph).

* Neighbours In = The arrow/edge that connects two nodes is directed from the head to the tail (x--->y), the values stored inside it are the keys (node id) of the edges head.   

* Neighbours Out = The arrow/edge that connects two nodes is directed from the head to the tail (x--->y), the values stored inside it are the keys (node id) of the edges tails.   



Method | Description | Complexity                  
------------ | -------------|----------                     
__init__()              |Constructor to create a new DiGraph Object with all it's characteristics.| O(1)
add_node()              |Adds a new node to the graph, in case the node already exists in the graph it will not be added again. |O(1)
remove_node()           |Removes a node from the graph by the specified id | O(E)
addEdge()               |Adds an edge to the graph when id1 is the head and id2 is the tail.| O(1)
removeEdge()            |Removes an edge from the graph, when id1 is the head and id2 is the tail| O(1)
all_in_edges_of_node()  |Returns a dictionary of the nodes connected to it (heads)| O(1)
all_out_edges_of_node() |Returns a dictionary of the nodes it is connected to (tails)| O(1)
v_size()                |Returns the number of vertices in this graph | O(1)
e_size()                |Returns the number of edges in this graph   | O(1)
get_mc()                |Returns the current amount of changes made to the graph.| O(1)
e_size_by_id()          |Returns the number of edges in this graph for the desired node| O(1)
get_all_v()             |Returns a dictionary view of all existing vertices in the graph in format of {key: Integer, value: Node}| O(1)
get_v_keys()            |Returns a dictionary view of all the keys contained in the graph| O(1)
get_items()             |Returns a dictionary view of all the items contained in the graph| O(1)
get_all_values()        |Returns a dictionary of all the values in the graph (Node Objects).| O(1)
__str__()               |Returns a String representing the graph | O(V+E) 


### GraphAlgo methods and complexity:

Method | Description | Complexity                  
------------ | -------------|----------
__init__()              |Initialize the DiGraph to a GraphAlgo to implement the methods on.|O(1)
createTransposedGraph() |Generate a new DiGraph with the reversed directions of the edges of the original graph.|
setAllTags()            |Resets the tags of all the Node in the graph.|O(V)
getAllTags()            |Returns the tags of all the Node in the graph.|O(1)
setAllWeightAndInfo()   |Sets the weight and info to all the Nodes.|O(V)
printAllTags()          |Prints all the tags.|O(V)
get_graph()             |Returns the DiGraph which the algorithms are operated on.|O(1)
get_transposed_graph()  |Returns the transposed Digraph.|O(1)
load_from_json()        |Loads a DiGraph from a json file format.|O(V+E)
save_to_json()          |Saves a DiGraph to a json file format.|O(V+E)
shortest_path()         |Finds the shortest path between two given node id.|O(V+E)
connected_component()   |Returns a List representing the SCC related to a given vertex.|O(V*(V+E))
connected_components()  |Returns a List of lists containing all the SCC of the given graph.|O(V*(V+E))
splitPos()              |Splits the string received from a json file to the pos of the Node.|O(1)
plot_graph()            |Display the graph in a graphics window.|O(V+E)


###Graphs visuilazations and Comparisons:

* *Red = JAVA*
* *Dark Blue = Our python implementation* 
* *Light Blue = python networkX* 


![alt-text](Graphs&Comparisons/ShortestPath.jpeg)



![alt-text](Graphs&Comparisons/ConnectedCopmponent.jpeg)


![alt-text](Graphs&Comparisons/ConnectedComponents.jpeg)
 


![alt-text](Graphs&Comparisons/1.jpeg)