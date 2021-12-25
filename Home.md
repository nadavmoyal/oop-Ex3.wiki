![alt text](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRUC7G6cLvCjY5-Sq4vRcieUJc_O4KjwMl8NQEKDTrAElDHc2178puykOjpVgY8XRASD_M&usqp=CAU)

Welcome to our first python project.In this project We built a platform that represents a weighted directional graph in python.
In this wiki page, we will elaborate on the algorithms that work on the graph, their runtimes on large-scale graphs, and also illustrate the graphs using a platform called "Plot".


## The algotithms:
#### Details of the algorithms that operate on the weighted directed graphs.
#### In this project we focused on 3 algorithmic operations that operate on the graphs.
 
##### `shortest_path()`: Returns the shortest path from node id1 to node id2 using [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra's_algorithm) .
##### 

##### `TSP()`Finds the shortest path that visits all the nodes in the list using [Depth-first search algorithm (DFS)](https://en.wikipedia.org/wiki/Depth-first_search).
##### `centerPoint()`Finds the node that has the shortest distance to it's farthest node using hat distance that [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra's_algorithm) returns. 


## We did tests on each class

## Second part - GUI visualization:

|          class                  | Details                             | 
| --------------------------------|:--------------------------------------:| 
|`NewPanel`,`NewFrame`|A classes that contains all the functions and calculations in order to display the graph and algorithms clearly on the screen.| 

## matplotlib visualization -G1.json ==== NEED TO CHANGE=====:
<img width="941" alt="‏‏Ex2GUI" src="https://user-images.githubusercontent.com/93326335/145728834-d757b6f7-267b-4ec1-88c5-b63603baf70e.PNG">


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

