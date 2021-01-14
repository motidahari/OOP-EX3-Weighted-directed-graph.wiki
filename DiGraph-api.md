
# class DiGraph:

This class represents the DS of a GraphInteface using several dictionaries.
* V = a dictionary to represent the vertices in the graph in a format of {key: integer,value: Node}.
* Nin = A dictionary to represent each node predecessors (inverted arrows) that are connected to it in a format of {key: integer,value: 
node_id1,node_id2 etc.}.
* Nout = A dictionary to represent each node successors (meaning it is the head of the arrow) that are connected to it in a format of {key: 
integer,value: node_id1,node_id2 etc.}
* total_E = A dictionary to contain the information of how many arrows are connected to a specific vertex.
this is helpful  when removing a node from the graph that way it is accesible in O(1)
* nodeSize -  a variable to know how many vertices currently exists in the graph.
* edgeSize - a variable to know how many edges (arrows) currently exists in the graph.
* mc - a variable to know how many changes had been made to the graph.



Method | Description | Parameters                 
------------ | -------------|----------                     
__init__()              |Constructor to create a new DiGraph Object with all it's characteristics.| optional
add_node()              |Adds a new node to the graph, in case the node already exists in the graph it will not be added again. |**node_id:** int , **tuple:** optional 
remove_node()           |Removes a node from the graph by the specified id |**node_id:** int
addEdge()               |Adds an edge to the graph when id1 is the head and id2 is the tail.|**node_id1:** int,**node_id2:** int,**weight:** float
removeEdge()            |Removes an edge from the graph, when id1 is the head and id2 is the tail|**node_id1:** int,**node_id2:** int
all_in_edges_of_node()  |Returns a dictionary of the nodes connected to it (heads)| **id1:** int
all_out_edges_of_node() |Returns a dictionary of the nodes it is connected to (tails)|**id1:** int
v_size()                |Returns the number of vertices in this graph |self
e_size()                |Returns the number of edges in this graph   |self
get_mc()                |Returns the current amount of changes made to the graph.|self
e_size_by_id()          |Returns the number of edges in this graph for the desired node|**id1:** int
get_all_v()             |Returns a dictionary view of all existing vertices in the graph in format of {key: Integer, value: Node}|self
get_v_keys()            |Returns a dictionary view of all the keys contained in the graph|self
get_items()             |Returns a dictionary view of all the items contained in the graph|self
get_all_values()        |Returns a dictionary of all the values in the graph (Node Objects).|self
__str__()               |Returns a String representing the graph |self


## Examples of use:

       graph = DiGraph()

    for x in range(7):
        graph.add_node(x)



    for key in graph.get_all_values():
        print("{} in -> {}".format(key.getKey(), graph.all_in_edges_of_node(key.getKey())))

    graph.add_edge(0,1,1)
    graph.add_edge(1,2,1)
    graph.add_edge(1,3,1)
    graph.add_edge(2,0,1)
    graph.add_edge(2,6,1)
    graph.add_edge(6,0,1)
    graph.add_edge(3,4,1)
    graph.add_edge(3,5,1)
    print()
    print("AFTER CONNECT THE GRAPH")
    print("size V= ", graph.v_size())
    print("size e_size = ", graph.e_size())
    print("size get_mc = ", graph.get_mc())
    print()
    for key in graph.get_all_values():
        print("{} in -> {}".format(key.getKey(), graph.all_in_edges_of_node(key.getKey())))
    print()
    for key in graph.get_all_values():
        print("{} out -> {}".format(key.getKey(), graph.all_out_edges_of_node(key.getKey())))

    print()
    graph.remove_node(0)
    print("after remove 0")

    print()
    for key in graph.get_all_values():
        print("{} in -> {}".format(key.getKey(), graph.all_in_edges_of_node(key.getKey())))
    print()
    for key in graph.get_all_values():
        print("{} out -> {}".format(key.getKey(), graph.all_out_edges_of_node(key.getKey())))

    print()
    print("size V= ", graph.v_size())
    print("size e_size = ", graph.e_size())
    print("size get_mc = ", graph.get_mc())


### Output:

     0 in -> {}
     1 in -> {}
     2 in -> {}
     3 in -> {}
     4 in -> {}
     5 in -> {}
     6 in -> {}

     AFTER CONNECT THE GRAPH
     size V=  7
     size e_size =  8
     size get_mc =  15
     
     0 in -> {2: 1.0, 6: 1.0}
     1 in -> {0: 1.0}
     2 in -> {1: 1.0}
     3 in -> {1: 1.0}
     4 in -> {3: 1.0}
     5 in -> {3: 1.0}
     6 in -> {2: 1.0}

     0 out -> {1: 1.0}
     1 out -> {2: 1.0, 3: 1.0}
     2 out -> {0: 1.0, 6: 1.0}
     3 out -> {4: 1.0, 5: 1.0}
     4 out -> {}
     5 out -> {}
     6 out -> {0: 1.0}

     after remove 0

     1 in -> {}
     2 in -> {1: 1.0}
     3 in -> {1: 1.0}
     4 in -> {3: 1.0}
     5 in -> {3: 1.0}
     6 in -> {2: 1.0}
     
     1 out -> {2: 1.0, 3: 1.0}
     2 out -> {6: 1.0}
     3 out -> {4: 1.0, 5: 1.0}
      4 out -> {}
      5 out -> {}
      6 out -> {}

      size V=  6
      size e_size =  5
      size get_mc =  16



      
        









