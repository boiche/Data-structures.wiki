_Source: [Dijkstra.cs](https://github.com/boiche/Data-structures/blob/master/Algorithms/Graphs/Dijkstra.cs)_

Computes the shortest path between `from` and `to`

# Remarks
Time complexity: O((V + N) * log(V)) : V(number of verticies), N(number of nodes) <br/>
Space: O(V) : V(number of verticies)

Initializes `visited` and `distances` helping dictionaries to keep track of visited nodes and shortest distance of each node and start node. Applies BFS to traverse the graph. Terminates when either _all nodes are visited_ or _target node is reached_.<br/>

# Tests
_Source: [DijkstraTests.cs](https://github.com/boiche/Data-structures/blob/master/Algorithms.Tests/Graphs/DijkstraTests.cs)_

Implemented unit tests try to reach the shortest path of the following graphs. <br/>
![weighted-graphs-l](https://github.com/user-attachments/assets/9cf03c1d-33cd-4785-a6d2-97e60e018630)

![tempsnip](https://github.com/user-attachments/assets/53f42962-2f10-424b-aa14-44b41216f622)
