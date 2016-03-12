This is a multi-threaded application to simulate distance vector routing protocol with Bellman-Ford and split horizon on multiple nodes. Routers send their cost for reaching all nodes within the network to its immediate neighbors. Nodes are actual sub-networks within an organization’s networking infrastructure. 

Config file is used to initialize the network topology on every run. The format for every line in the config file is: 

_ipAddress_ _neighbor_

Where _neighbor_ has a “yes/no” value which indicates whether the node is a directly connected neighbor or not. The graph config files used are available in graphs config folder.

IP addresses of the nodes have been used as the destinations in the forwarding tables, and in the update messages. 

Though RIP protocol supports both request and update messages, herein only periodic updates with update messages is supported. 

The nodes within the network use UDP to send update messages. Update message contains a list of IP addresses, and a corresponding cost for reaching each IP address. After receiving update messages from its neighbors, a router will use the Bellman-Ford algorithm to update its routing table. If the router updates any costs in its table, it will send an update message to its immediate neighbors. 


Following parameters are taken as command line arguments:

1.	config-file : name of the config file, which should be in the same folder from where the program is being invocated

2.	Port number: identifies the port that routing application will use to communicate

3.	default-ttl: default time-to-live value for the records in routing table

4.	default-infinity: Infinity is the default value for indicating that a node is not reachable

5.	update-period: Indicates the default frequency for sending update messages

6.	split-horizon (0 or 1): Boolean variable which indicates whether split horizon is to be used when advertising costs to neighbors

Invocation format: _config-file_ _port-no_ _default-ttl_ _default-infinity_ _update-period_ _split-horizon (0 or 1)_

Example: 
./DV config 65528 90 16 30 0

Separate threads are used for:
* receiving update messages from neighbors 
* processing updated messages and thus update the graph and routing table
* sending periodic update messages

[Implementation Details](https://github.com/sid4/distributed-async-dv/wiki/Implementation-Details)