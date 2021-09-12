This is the main class that runs the pathfinding system. This contains all of the nodes and connections that are part of the system; you should be able to instantiate as many as you want at a single time.

For information about the nodes in the network, see [[AquilaNode]].

### new Aquila()

*Constructor*

Create a pathfinding network. No other initial setup is needed.

### Aquila::AddNode(data)

*Returns: AquilaNode*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| data           | *              | Data to attach to each node |

### Aquila::RemoveNode(node)

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| node           | AquilaNode     | The node to remove from the network |

### Aquila::ClearNodes()

*Returns: N/A*

Removes every node from the network. (References to existing nodes will still exist, but will not be very useful anymore.);

### Aquila::ConnectNodes(a, b, cost*, bidirectional*)

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| a              | AquilaNode     | The first node of the connection you want to create |
| b              | AquilaNode     | The second node of the connection you want to create |
| cost           | number         | The cost of the connection between the two nodes (optional, defaults to 1) |
| bidirectional  | boolean        | Whether the connection should be one-way (`a` has a connection to `b`, but `b` does not have a connection to `a`) or two-way |

### Aquila::DisconnectNodes(a, b)

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| a              | AquilaNode     | The first node of the connection you want to break |
| b              | AquilaNode     | The second node of the connection you want to break |

### Aquila::Size()

*Returns: integer*

### Aquila::GetAllNodes()

*Returns: array*

### Aquila::Navigate(source, destination)

*Returns: { route, stops, total_cost } or undefined*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| source         | AquilaNode     | The node in the network you would like to start navigating from |
| destination    | AquilaNode     | The node in the network you would like to navigate to |



