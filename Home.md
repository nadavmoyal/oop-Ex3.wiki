Welcome to our first python project.In this project We built a platform that represents a weighted directional graph in python.
In this wiki page, we will elaborate on the algorithms that work on the graph, their runtimes on large-scale graphs, and also illustrate the graphs using a platform called "Plot" using the library [Matplotlib](https://en.wikipedia.org/wiki/Matplotlib).


## The algorithms:
#### Details of the algorithms that operate on the weighted directed graphs.
#### In this project we focused on 3 algorithmic operations that operate on the graphs.
 
##### `shortest_path()`: Returns the shortest path from node id1 to node id2 using [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra's_algorithm) .
##### 

##### `TSP()`Finds the shortest path that visits all the nodes in the list using [Depth-first search algorithm (DFS)](https://en.wikipedia.org/wiki/Depth-first_search).
##### `centerPoint()`Finds the node that has the shortest distance to it's farthest node using hat distance that [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra's_algorithm) returns. 



## outputs:
## Visualization of the graph:
RAM - 20.0 GB
| 1000V, 9000E | 10000V, 90000E | 100000V, 2000000E |  
|:---------:|:---------:|:---------:| 
|![1_000](https://user-images.githubusercontent.com/79272744/147395246-b4c37d2a-7737-4db6-a6d3-ea573094ec38.png)| ![10_000](https://user-images.githubusercontent.com/79272744/147395250-b8d1fd52-4cee-4c49-9f89-97bdff483134.png)| ![100_000](https://user-images.githubusercontent.com/79272744/147395252-166fb6be-bbb6-4f85-a398-be461cccdbfc.png)|




## Diagram of the project  ==== NEED TO CHANGE=====: 
(It is recommended to zoom in.)
![Ex2](https://user-images.githubusercontent.com/79272744/145713175-c69f347b-c187-4c20-adfc-91cd1e0b90e9.png)

### RunTime  ==== NEED TO CHANGE=====:
1000V , 10000E :
building graph - 1.76 sec
,isconnected - 0.3 sec
,remove - 0.26 sec
,shortpathdist - 0.31 sec 

10000V , 100000E :
building graph - 4.44 sec
,shortpathdist - 0.31 sec

100000V, 1000000E :
building graph - 19 sec
,shortpathdist - 0.35 sec

