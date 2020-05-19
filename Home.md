POINTS NEED TO REMEMBERED
1 DISCOVERY TIME : The first time when the node is discovered during DFS call.
2 LOWEST TIME : the time which the current node is reached via child when DFS call happened.(min(low[cur],disc[child]))
3 BACKEDGE : when during DFS call on graph if the child of particular node is visited and that is not the parent of current node then this edge is called as BACKEDGE.
4 ARTICULATION POINTS : the vertices of a graph which when removed along with its all edges then the no of connected components of a graph will increase.(or split into subcomponents)
5 BRIDGES : those edges of a graph which when removed result into a group of subcomponents of a graph.
