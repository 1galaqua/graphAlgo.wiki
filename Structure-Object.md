# UML

[![umlEx3.jpg](https://i.postimg.cc/02RPZgdM/umlEx3.jpg)](https://postimg.cc/rzJBFPHM)

## Object Parameters


* **Nodes**: All node have as parameter :
> 1. An id of type int. 
> 2. A pos that is a Tuple that contain the coordinate of the point with 3 floats.
> 3. A dictionary other_to_me that represent the other nodes that have a directed edge to it(the node) , the key is the source node and the value a tuple (id,weight).
> 4. A dictionary me_to_other that represent all the destination of the directed edge from the node , the key is the destination node and the value a tuple (id,weight).
> 5. A weight of type float that represent the weight of the node we use it in the algorithms.
> 6. A tag of type integer that is used as a flag for the algorithm to know if the node was visited or not.
> 7. A prev of type int that is used to recreate the shortest path.
> 8. dist of type float used also for the algorithm that represent the distance from a source node to it.
* Note: the constructor get as input only the id and the Tuple of float.

* **DiGraph**: All Digraph have as parameter:
> 1. A dictionary NodesMap that represent all the node in the graph with key id and the value the object node.
> 2. An integer that represent the numbers of nodes 
> 3. An integer that represent the numbers of edges 
> 4. An integer that represent the numbers of modification that occur in the graph 

* **GraphAlgo**: All the GraphAlgo have as parameter:
> 1. An object of type DiGraph that represent the graph

