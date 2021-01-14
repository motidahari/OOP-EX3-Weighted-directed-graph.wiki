

# TestNode
    """
    Unitest for class Node, using setUp() method to create Node objects before each test is executed.
    """

    def setUp(self):
        """
        Computing 200 new Node objects, and checking if each node had being created successfully without any error
        by the length of the list to which the Nodes were added.
        """

    def test_create_pos(self):
        """
        test to create 3D positions to the Node.
        :return: asserts if the two strings are equal.
        """

    def test_get_key(self):
        """
        test for get_key() method for Node object while iterating over the list created in setUp() method.
        In case one of the node's key doesn't match I in the range of indexes raises not an equal error.
        """

    def test_get_pos(self):
        """
        Iterating over the list of Nodes and comparing between the two 3D pos strings, in case they aren't equal raises
        a not equal error.
        """

    def test_get_info(self):
        """
        Iterating over the list of Nodes assigning info and then comparing between the info strings, in case they
        aren't equal raises a not equal error.
        """

    def test_get_weight(self):
        """
        Iterating over the list of Nodes and assigning the random number as the weight, then comparing between the
        random number and the value returned by get_weight() method.
        """

    def test_get_tag(self):
        """
        Iterating over the list of Nodes and assigning the random number as the tag, then comparing between the
        random number and the value returned by get_tag() method.
        """

    def test_set_info(self):
        """
        Iterating over the list of Nodes and assigning the random string as the info, then comparing between the
        two to check if the value returned by the get_info() method is equal to the stringSet created and the old info string,
        raises a not equal error in case the new stringSet isn't equal to the value return by the get_info() method
        meaning the set function didn't work.
        """

    def test_set_weight(self):
        """
        Iterating over the list of Nodes and assigning the random number as the weight, then comparing between the
        random number and the value returned by get_weight() method to confirm set_weight() function worked properly.
        """

    def test_set_pos(self):
        """
        Iterating over the list of Nodes and assigning the random number as the pos, then comparing between the
        random number and the value returned by get_pos() method to confirm set_pos() function worked properly.
        and between the old pos that was assigned to the Node.
        """

    def test_set_tag(self):
        """
        Iterating over the list of Nodes and assigning the random number as the tag, then comparing between the
        random number and the value returned by get_tag() method to confirm set_tag() function worked properly.
        and between the old tag that was assigned to the Node.
        """

# TestDiGraph

    def setUp(self):
        """
        We are running on range 200, we add 200 nodes to the graph.
        This function tests the constructor function for the class DiGraph
        """

    def test_v_size(self):
        """
        We are running on range 21, we remove 21 nodes from the graph.
        This function tests the v_size function for the class DiGraph
        """

    def test_e_size(self):
        """
        We are running on by all vertex, connect each vertex to key + 1 and key + 2
        This function tests the e_size function for the class DiGraph
        """

    def test_get_all_v(self):
        """
        We are running on by all vertex in the graph, and try to add the same key from the graph to a new graph.
        we check the keys from graph1 to graph2 and check the number of ms and e_size and v_size.
        This function tests the get_all_v function for the class DiGraph.
        """

    def test_get_all_values(self):
        """
        We are running on by all vertex in the graph, and try to add the same key from the graph to a new graph.
        we check the keys from graph1 to graph2 and check the number of ms and e_size and v_size.
        This function tests the get_all_values function for the class DiGraph.
        """

    def test_get_v_keys(self):
        """
        We are running on by all vertex in the graph, and try to add the same key from the graph to a new graph.
        we check the keys from graph1 to graph2 and check the number of ms and e_size and v_size.
        This function tests the get_v_keys function for the class DiGraph.
        """

    def test_get_items(self):
        """
        We are running on by all vertex in the graph, and try to add the same key from the graph to a new graph.
        we check the keys from graph1 to graph2 and check the number of ms and e_size and v_size.
        This function tests the get_items function for the class DiGraph.
        """

    def test_all_in_edges_of_node(self):
        """
        We are running on by all vertex, connect each vertex to key + 1 and key + 2.
        we check the number of edges in the graph by node_id.
        This function tests the all_in_edges_of_node function for the class DiGraph.
        """

    def test_all_out_edges_of_node(self):
        """
        We are running on by all vertex, connect each vertex to key + 1 and key + 2.
        we check the number of edges in the graph by node_id.
        This function tests the all_out_edges_of_node function for the class DiGraph.
        """



    def test_get_mc(self):
        """
        We are running on by all vertex, connect each vertex to key + 1.
        This function tests the get_mc function for the class DiGraph
        """


    def test_add_edge(self):
        """
        We are running on by all vertex, connect each vertex to key + 1.
        and try to make more content from the vertex in the graph and remove nodes from the graph.
        This function tests the add_edge function for the class DiGraph.
        """


    def test_add_node(self):
        """
        We are running on by range 200, try to add random key in the graph.
        and try to add and remove nodes from the graph.
        This function tests the add_node function for the class DiGraph.
        """

    def test_remove_node(self):
        """
        We are running on by range 50, try to add random key in the graph.
        and try to add and remove nodes from the graph.
        This function tests the add_node function for the class DiGraph.
        """

    def test_remove_edge(self):
        """
        We are running on by all the vertex, try to connect each node to node_key + 1.
        and try to add and remove nodes and edges from the graph.
        This function tests the remove_edge function for the class DiGraph.
        """

# TestGraphAlgo


    def setUp(self):
        """
        We are called to func1 that run by all the jsons in and create objects of algo and graphs,
        each object we added to the list and check the other functions by the lists.
        """


    def func1(self):
        """
        run by all the jsons in and create objects of algo and graphs,
        each object we added to the list and check the other functions by the lists.
        """


    def func2(self):
        """
        create specific graph for some tests.
        with 9 vertexes.
        """



    def test_connected_component(self):
        """
        run by func2 and check the connected_component by each node in the graph.
        This function tests the connected_component function for the class DiGraph
        """


    def test_connected_components(self):
        """
        run by func2 and check the connected_components of the graph.
        This function tests the connected_components function for the class DiGraph
        """


    def test_create_transposed_graph(self):
        """
        run by func2 and check the create_transposed_graph of the graph.
        This function tests the create_transposed_graph function for the class DiGraph
        """

    def test_set_all_tags(self):
        """
        run by all the jsons file and check the set_all_tags of the graph.
        This function tests the set_all_tags function for the class DiGraph
        """


    def test_get_all_tags(self):
        """
        run by all the jsons file and check the get_all_tags of the graph.
        This function tests the get_all_tags function for the class DiGraph
        """


    def test_set_all_weight_and_info(self):
        """
        run by all the jsons file and check the set_all_weight_and_info of the graph.
        This functions tests the set_all_weight_and_info function for the class DiGraph
        """


    def test_get_graph(self):
        """
        run by all the jsons file and check the get_graph of the graph.
        This function tests the get_graph function for the class DiGraph
        """


    def test_load_from_json(self):
        """
        run by all the jsons file and check the load_from_json of the graph.
        This function tests the load_from_json function for the class DiGraph
        """


    def test_save_to_json(self):
        """
        run by all the jsons file and check the save_to_json of the graph.
        This function tests the save_to_json function for the class DiGraph
        """

    def test_shortest_path(self):
        """
        run by func2 and check the shortest_path of the graph.
        This function tests the shortest_path function for the class DiGraph
        """


    def test_split_pos(self):
        """
        run by func2 and check the split_pos of the graph.
        This function tests the split_pos function for the class DiGraph
        """

    def test_chack_value(self):
        """
        run by func2 and check the chack_value of the graph.
        This function tests the chack_value function for the class DiGraph
        """
