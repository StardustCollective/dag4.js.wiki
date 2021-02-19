## Node API:

Interact with a Hypergraph node directly using the end-points defined here: 

http://apidoc-dev.constellationnetwork.io.s3-website-us-west-1.amazonaws.com/node-public

You may also use the [DAG4.js](https://github.com/StardustCollective/dag4.js) library which provides a convenient wrapper around these APIs.

`hgNode = dag.network.validatorNode(NODE_URL);`

`hgNode.getAddressBalance(DAG_ADDRESS)`