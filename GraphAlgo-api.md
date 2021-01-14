
GraphAlgo class implements GraphAlgoInterface methods to perform all sort of manipulations on a Directed weighted
graph of DiGraph object. The different algorithms performed on the graph include finding the shortest path using
Dijkstra's algorithm and finding how many SCCs exist in the graph using Tarjan's algorithm.

Method | Description | Parameters                  
------------ | -------------|----------
__init__()              |Initialize the DiGraph to a GraphAlgo to implement the methods on.|
createTransposedGraph() |Generate a new DiGraph with the reversed directions of the edges of the original graph.|
setAllTags()            |Resets the tags of all the Node in the graph.|**t:** float
getAllTags()            |Returns the tags of all the Node in the graph.|
setAllWeightAndInfo()   |Sets the weight and info to all the Nodes.|**t:** float
printAllTags()          |Prints all the tags.|
get_graph()             |Returns the DiGraph which the algorithms are operated on.|
get_transposed_graph()  |Returns the transposed Digraph.|
load_from_json()        |Loads a DiGraph from a json file format.|self, **file_name:** str
save_to_json()          |Saves a DiGraph to a json file format.|self, **file_name:** str
shortest_path()         |Finds the shortest path between two given node id.|**id1:** int, **id2:** int
connected_component()   |Returns a List representing the SCC related to a given vertex.|**id1:** int
connected_components()  |Returns a List of lists containing all the SCC of the given graph.|
splitPos()              |Splits the string received from a json file to the pos of the Node.|**pos:** str
plot_graph()            |Display the graph in a graphics window.|


## Examples of use:

    graph = DiGraph()

    for x in range(7):
        graph.add_node(x)

    for x in graph.get_all_values():
        graph.add_edge(x.getKey(),x.getKey()+1,x.getKey()+1)
        graph.add_edge(x.getKey(),x.getKey()-1,x.getKey()+1)

    graph.add_node(8)
    graph.add_node(9)


    algo = GraphAlgo(graph)
   
    print(graph)
    print("2 -> 2 is: {}".format(algo.shortest_path(2,2)))
    print("2 -> 7 is: {}".format(algo.shortest_path(2,7)))
    print("2 -> 3 is: {}".format(algo.shortest_path(2,3)))
    print("1 -> 6 is: {}".format(algo.shortest_path(1,6)))
    print("5 -> 1 is: {}".format(algo.shortest_path(5,1)))
    print("4 -> 0 is: {}".format(algo.shortest_path(4,0)))

### Output:

    Vertices: 9, Edges: 12, MC: 21
    (0 -> 1) w = 1.0, 
    (1 -> 2) w = 2.0, 
    (1 -> 0) w = 2.0, 
    (2 -> 3) w = 3.0, 
    (2 -> 1) w = 3.0, 
    (3 -> 4) w = 4.0, 
    (3 -> 2) w = 4.0, 
    (4 -> 5) w = 5.0, 
    (4 -> 3) w = 5.0, 
    (5 -> 6) w = 6.0, 
    (5 -> 4) w = 6.0, 
    (6 -> 5) w = 7.0, 

    2 -> 2 is: (0, [2])
    2 -> 7 is: (-1, [])
    2 -> 3 is: (3.0, [2, 3])
    1 -> 6 is: (20.0, [1, 2, 3, 4, 5, 6])
    5 -> 1 is: (18.0, [5, 4, 3, 2, 1])
    4 -> 0 is: (14.0, [4, 3, 2, 1, 0])


# GraphAlgo
    GraphAlgo class implements GraphAlgoInterface methods to perform all sort of manipulations on a Directed weighted graph of DiGraph object. The different algorithms performed on the graph include finding the shortest path using
    Dijkstra's algorithm and finding how many SCCs exist in the graph using Tarjan's algorithm.

    def __init__(self, graph=None):
        """
        GraphAlgo implements the interface GraphAlgoInterface. The different methods to be performed on a directed weighted graph such as the shortest 
        path from two given vertices (Dijkstra's algorithm), determine how many SCC (strongly connected component) exists in the graph. 
        exploration of the graph with a BFS algorithm. Other methods such as save/load a graph into a JSON file format,
        As well as a method for a user GUI.
        """

    def createTransposedGraph(self, graph) -> DiGraph:
        """
        Generates a reversed version of the given graph by iterating over the graph and creating a new DiGraph with the opposite direction of the arrows.
        """


    def setAllTags(self, t: float):
        """
        Sets al nodes' tags value to a given integer number t
        @param t - value of the tag to set.
        """


    def getAllTags(self):
        """
        return the dict of tags.
        """
        return self.tags

    def setAllWeightAndInfo(self, t: float):
        """
        Sets the weight and info of all vertices in the graph to 't' and an empty string.
        :param t: the weight to set.
        """

    def printAllTags(self):
        """
        prints all the dict tags of the graphs nodes.
        """

    def get_graph(self) -> GraphInterface:
        """
        :return: the directed graph on which the algorithm works on.
        """


    def get_transposed_graph(self) -> GraphInterface:
        """
        :return: the transposed directed graph on which the algorithm works on.
        """


    def load_from_json(self, file_name: str) -> bool:
        """
        Loads a graph from a json file.
        @param file_name: The path to the JSON file
        @returns True if the loading was successful, False o.w.
        """


    def save_to_json(self, file_name: str) -> bool:
        """
        Saves the graph in JSON format to a file
        @param file_name: The path to the out file
        @return: True if the save was successful, Flase o.w.
        """

    def shortest_path(self, id1: int, id2: int) -> (float, list):
        """
        Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm.
        after checking for both id1 and id2 exist in the graph and they're not equal we initially reset all vertices weight and info to -1.
        iterating over the node neighbors and calculating the weight of the different paths, on the occasion that the last known distance
        (the sum of weight) is larger than the currently known distance we update it to the current weight and thread the previous info to the current node info.
        @param id1: The start node id
        @param id2: The end node id
        @return: a tuple of the distance of the path, and the path as a list.

        Examples of paths:
        g_algo.addEdge(0,1,1) 0----->1
        g_algo.addEdge(1,2,4) 1---->2
        g_algo.shortestPath(0,1)
        (1, [0, 1]) given there's one edge connecting them
        g_algo.shortestPath(0,2)
        (5, [0, 1, 2]) 5 being the total weight of the edges and the list as the path.
        """


    def connected_component(self, id1: int) -> list:
        """
        Finds the Strongly Connected Component(SCC) that node id1 is a part of.
        @param id1: The node id
        @return: The list of nodes in the SCC
        """


    def connected_components(self) -> List[list]:
        """
        Finds all the Strongly Connected Component(SCC) in the graph.
        @return: The list of all SCC
        """


    def plot_graph(self) -> None:
        """
        Plots the graph, if the nodes have a position, the nodes will be placed there.
        Otherwise, they will be placed in a random position.
        @return: None
        """


    def checkValue(self, checkList) -> list:


    def splitPos(self, pos: str) -> list:
        """
        this method is used mainly when loading a graph from a JSON file,
        in case there are no pos assigned to the node a random pos will be assigned to it.
        otherwise, this method will split the string and return a list containing the pos of the current node.
        """







