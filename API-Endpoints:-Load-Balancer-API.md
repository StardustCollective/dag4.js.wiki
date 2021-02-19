## Load Balancer API:

A load balancer is optional and provides convenience to the network as it is aware of all the Nodes in the cluster. Instead of knowing the IP address of a node, clients may use the known URL of the load balancer. The load balancer provided by Constellation uses sticky sessions so the same Node is used over a short period of time.

Interact with the Load Balancer as you would a node using the end-points defined here: 

http://apidoc-dev.constellationnetwork.io.s3-website-us-west-1.amazonaws.com/node-public

You may also use the [DAG4.js](https://github.com/StardustCollective/dag4.js) library which provides a convenient wrapper around these APIs.

`hgNode = dag.network.loadBalancer("http://lb.constellationnetwork.io:9000");`

`hgNode.getClusterInfo()`