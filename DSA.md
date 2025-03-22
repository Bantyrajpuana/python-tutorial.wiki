# DSA (data structure algorithm)
### graphs
a graph is a non-linear data structured that consists of vertices(nodes) and edges..
a vertex also called nodes,is a point or a object in the graph .. and edge is used to connect two vertex with each other.
graph are non-linear because the data structure allows us to have different paths to get from one vertex to another ,unlike with linear data structure like arrays or linked list..  

### graph properties
**weighted graph**  --  where the edge have values. the weight value of an edge can represent thing like distance ,capacity ,time or probability ...
**connected graph ** -- where all the vertex are connected through edges somehow . a graph is not connected  ,is graph with isolated(disjoint) subgraphs or single isolated vertices..
**directed graph** -- also known as digraph, when the edges between the vertex pairs have a direction.the direction of an edge can represent things like hierarchy or flow..
**cyclic graph**
_directed cyclic_ --when you can follow a path along the directed edge that goes in circles , (removing the directed edge from F to G makes the directed graph not cyclic anymore)..
_Undirected cyclic_ -- when you came back to some any vertex you started at without using the same edge more than once .

## graph representation
###adjacency matrix graph representation
### adjacency list graph representation

##graph implementation
### basic graph implementation
before we run algorithm on a graph ,we first implement in somehow .... to implement a graph we will use adjacency matrix 

`
vertexData = ['a','b','g','u']
adjacency_matrix = [[0,1,1,1]
                   [1,0,0,1]
                   [0,1,1,1]
                   [1,0,0,1]
                 ]

def print_adjacency_matrix(matrix):
   for row in matrix:
      print(row)
print(vertexdata)
print_adjacency_matrix(adjacency_matrix)

`
## graph implementation in graph
a more proper way to store  a graph is to add an abstraction layer using classes so that a graph vertices ,edges and relevant method like algorithm that we will implement later  are contained in one place.
programming language with built in object- oriented functionally like python , make implementation of graphs using classes much easier than languages like c, without this built in functionality..

## implementation of directed and weighted graphs
to implement a graph that is directed and weighted ,we just need to do a few changes to previous umplementation of the undirected graph...


