
This class represents the DS of a GraphInteface using several dictionaries.
* V = a dictionary to represent the vertices in the graph in a format of {key: integer,value: Node}.
* Nin = A dictionary to represent each node predecessors (inverted arrows) that are connected to it in a format of {key: integer,value: 
node_id1,node_id2 etc.}.
* Nout = A dictionary to represent each node successors (meaning it is the head of the arrow) that are connected to it in a format of {key: 
integer,value: node_id1,node_id2 etc.}
* total_E = A dictionary to contain the information of how many arrows are connected to a specific vertex.
this is helpful  when removing a node from the graph that way it is accessible in O(1)
* nodeSize -  a variable to know how many vertices currently exist in the graph.
* edgeSize - a variable to know how many edges (arrows) currently exist in the graph.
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

     after removing 0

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


# DiGraph
"""This class represents the DS of a GraphInteface using several dictionaries.
    V = a dictionary to represent the vertices in the graph in a format of {key: integer,value: Node}.
    Nin = A dictionary to represent each node predecessors (inverted arrows) that are connected to it in a format of {key: integer,value: node_id1,node_id2 etc.}.
    Nout = A dictionary to represent each node successors (meaning it is the head of the arrow) that are connected to it in a format of {key: integer, value: node_id1,node_id2, etc.}
    total_E = A dictionary to contain the information of how many arrows are connected to a specific vertex.
    this is helpful  when removing a node from the graph that way it is accessible in O(1)
    nodeSize -  a variable to know how many vertices currently exist in the graph.
    edgeSize - a variable to know how many edges (arrows) currently exist in the graph.
    mc - a variable to know how many changes had been made to the graph.
     """


    def v_size(self) -> int:
        """
        Returns the number of vertices in this graph
        @return: The number of vertices in this graph
        """

    def e_size(self) -> int:
        """
        Returns the number of edges in this graph
        @return: The number of edges in this graph
        """
    def e_size_by_id(self,id1) -> int:
        """
        Returns the number of edges in this graph
        @return: The number of edges in this graph
        """


    def get_all_v(self) -> dict:
        """
        return a dictionary of all the nodes in the Graph, each node is represented using apair  (key, node_data)
        """

    def get_all_values(self) -> dict:
        """
        return a dictionary of all the values in the graph dictionary.
        """

    def get_items(self) -> dict:
        """

        return a dictionary of all the items in the graph.
        """

    def get_v_keys(self) -> dict:
        """
        return a dictionary of all the keys in the graph.
        """

    def all_in_edges_of_node(self, id1: int) -> dict:
        """return a dictionary of all the nodes connected to (into) node_id ,
        each node is represented using a pair (key, weight)
         """

    def all_out_edges_of_node(self, id1: int) -> dict:
        """return a dictionary of all the nodes connected from node_id , each node is represented using a pair (key,
        weight)
        """

    def get_mc(self) -> int:
        """
        Returns the current version of this graph,
        on every change in the graph state - the MC should be increased
        @return: The current version of this graph.
        """

    def add_edge(self, id1: int, id2: int, weight: float) -> bool:
        """
        Adds an edge to the graph.
        @param id1: The start node of the edge
        @param id2: The end node of the edge
        @param weight: The weight of the edge
        @return: True if the edge was added successfully, False o.w.

        Note: If the edge already exists or one of the nodes does not exist the functions will do nothing
        """


    def add_node(self, node_id: int, pos: tuple = None) -> bool:
        """
        Adds a node to the graph.
        @param node_id: The node ID
        @para
        m pos: The position of the node
        @return: True if the node was added successfully, False o.w.
        Note: if the node id already exists the node will not be added
        :param pos:
        :param pos:
        """


    def remove_node(self, node_id: int) -> bool:
        """
        Removes a node from the graph.
        @param node_id: The node ID
        @return: True if the node was removed successfully, False o.w.
        Note: if the node id does not exist the function will do nothing
        """


    def remove_edge(self, node_id1: int, node_id2: int) -> bool:
        """
        Removes an edge from the graph.
        @param node_id1: The start node of the edge
        @param node_id2: The end node of the edge
        @return: True if the edge was removed successfully, False o.w.

        Note: If such an edge does not exist the function will do nothing
        """

