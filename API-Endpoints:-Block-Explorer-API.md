## Block Explorer API:

The block explorer is a service for providing the global state of the Hypergraph. All confirmed transactions are stored here and can be queried using the provided end-points.

http://apidoc-dev.constellationnetwork.io.s3-website-us-west-1.amazonaws.com/block-explorer

The [DAG4.js](https://github.com/StardustCollective/dag4.js) library also provides a convenient wrapper around these APIs too.

`hgNode = dag.network.blockExplorer(BLOC_EXPLORER_URL);`

`hgNode.getTransactionsByAddress(DAG_ADDRESS)`