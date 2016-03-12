# Graph Data Structure

A standard 2-D integer array is used for representing the graph vertices and edges. To identify which row or column represents which node, a separate data structure is used. It is an array of following
structure:
````````````````
typedef struct {
//identifies if this node is a neighbour or not
unsigned char isNeighbour;
// Flag to check if any msg has been received from the node.
int msg_recvd;
//ip of the node
char *ip;
} GraphNode;
````````````````

For identifying which row/column index correspond to which node in graph, we lookup for the node at that index in the array of GraphNode.

# Routing Table Data Structure
Following is the structure for storing routing table.
````````````````
typedef struct {
//desitination of the route
char *destination;
//next hop of the route
char *next_hop;
//cost for this route
int cost;
//ttl for this route
int ttl;
//for split horizon-no more used
char *learnt_from;
} RouteEntry;
````````````````
Again we use the GraphNode array to map the rows and columns with the node.

# Multi-threaded Implementation
## Threads
Three threads are being used in our application:
1. Receiver Thread: It just receives a packet from the UDP socket and enqueues it in the common data structure
2. Main/Processing Thread: Initially it initializes the application and once it is done with it, it acts as a thread to purely process the messages received.
3. Periodic Update Thread: This thread sends the periodic advertisement to its neighbours and decrements the TTL.
## Common Data Structure
A queue of following structure is used for storing the messages received:
````````````````
typedef struct QueueNode {
//message received
char *msg;
//ip from which the message was received
char *from;
//next node
struct QueueNode *next;
} QueueNode;
````````````````
##Mutex
Two mutex are used in our implementation:

1. For limiting access to the shared queue
    The mutex lock is used while enqueuing from the receiving thread and while dequeing from the message processing thread, so as to keep the data structure consistent
2. For limiting acess to the routing table
    The mutex lock is used while making changes in the routing table, i.e. during executing distance vector/bellman ford algo. As well as when the advertisements are being sent to the neighbour. This is to avoid sending inconsistent data to the neighbours

##Counting Semaphore
A counting semaphore is used to avoid busy waiting in the message processing thread. For every message received, signal() is invoked on the semaphore. Before processing any message in the message processing thread, wait() is invoked on the semaphore. This ensures the minimal wastage of CPU cycles.