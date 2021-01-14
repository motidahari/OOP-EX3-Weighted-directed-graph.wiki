
GraphAlgo class implements GraphAlgoInterface methods to perform all sort of manipulations on a Directed weighted
graph of DiGraph object. The different algorithms performed on the graph include finding the shortest path usnig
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










