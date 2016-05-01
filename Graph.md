#Implementation
Note on the implementation of the graph data structure. In order to account for how D3 handles edge objects in the force layout (which points to the indexes in the node array of the source and target), the additional variable idx keeps track of a node's "real" location in the array, as if no nodes were deleted at all. 
