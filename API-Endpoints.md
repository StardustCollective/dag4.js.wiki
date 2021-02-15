# Overview

Hypergraph nodes and the block explorer accept HTTP requests.

## Node API:

Interact with a Hypergraph node directly using the end-points defined here: 

http://apidoc-dev.constellationnetwork.io.s3-website-us-west-1.amazonaws.com/node-public

You may also use the [DAG4.js](https://github.com/StardustCollective/dag4.js) library which provides a convenient wrapper around these APIs.

`hgNode = dag.network.validatorNode(NODE_URL);`

`hgNode.getAddressBalance(DAG_ADDRESS)`

## Block explorer API:

The block explorer is a service for providing the global state of the Hypergraph. All confirmed transactions are stored here and can be queried using the provided end-points.

http://apidoc-dev.constellationnetwork.io.s3-website-us-west-1.amazonaws.com/block-explorer

The [DAG4.js](https://github.com/StardustCollective/dag4.js) library also provides a convenient wrapper around these APIs too.

`hgNode = dag.network.blockExplorer(BLOC_EXPLORER_URL);`

`hgNode.getTransactionsByAddress(DAG_ADDRESS)`