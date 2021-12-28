## TSP


## isConnected
  we make a BFS over all the nodes in the graph if a node was visited his tag will be 1 else 0 , after the BFS if there is one  node with tag = 0 then return false , we after that reverse all the edges of the graph and made another time BFS on it if we get this time a node that was not visited then return false else return true.



## CenterPoint
   If the graph is not connected return -1.

   we put in list of max shortest_path of each node in the graph
   and take the minimum_path in the list.
   Return the ID to which the path belongs,minimum_path weight


## shortest_Path
  we use dijkstra's algorithm:
  For each vertex, it is marked whether they visited it or not and what is the distance from the vertex of the source, which we will mark in S. At first 
  all the vertices are marked as unvisited, and their distance is defined as infinity.
  Algorithm loop:

 As long as there are any peaks we have not visited:
 Mark X (current vertex. In the first iteration this is the vertex vertex S) as the vertex visited.
 For each vertex Y that is X's neighbor and we have not yet visited it:
 Y is updated so that its distance is equal to the minimum value between two values: between its current distance, and the weight of the arc connecting X 
 and Y plus the distance between S and X.
 Select a new vertex X as the vertex that is at this point the distance from the source node S is the shortest of all the vertices in the graph that we 
 have not yet visited.