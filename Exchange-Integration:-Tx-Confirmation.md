# Monitor a transaction

When a transaction is sent to a node the payload response will include the tx hash that can be used to monitor and track the tx to confirmation.

```ts
dag4.network.loadBalancerApi.postTransaction(tx);
```
Response
```
{
  "timestamp":1615510933349,
  "hash":"d4dc1ae964bdb4c3b03840a0d04e1521de9d2c5de7f3e89766b5b0af3e1ef54e",
  "sender":"DAG4So5o9ACx5BFQha9FAMgvzkJAjrbh3zotdDax",
  "receiver":"DAG5QZjZkH4JtTr9oaDi1nQHsYNJxVtsXuzSpxHM",
  "amount":100000000000
}
```

Check with the Load Balancer that tx transaction has been accepted correctly.

```ts
dag4.network.loadBalancerApi.checkTransaction(txHash);
```
http://lb.exchanges.constellationnetwork.io:9000/transaction/d4dc1ae964bdb4c3b03840a0d04e1521de9d2c5de7f3e89766b5b0af3e1ef54e
```
{"transaction":{"edge":{"observationEdge":{"parents":[{"hashReference":"DAG4So5o9ACx5BFQha9FAMgvzkJAjrbh3zotdDax","hashType":"AddressHash","baseHash":null},{"hashReference":"DAG5QZjZkH4JtTr9oaDi1nQHsYNJxVtsXuzSpxHM","hashType":"AddressHash","baseHash":null}],
"data":{"hashReference":"10174876e80064143255a6a42cde224ab62a6441f1a6de1faf10604d29b6d9056f3a4282cd30a72121010",
"hashType":"TransactionDataHash","baseHash":null}},"signedObservationEdge":{"signatureBatch":{"hash":"d4dc1ae964bdb4c3b03840a0d04e1521de9d2c5de7f3e89766b5b0af3e1ef54e","signatures":[{"signature":"304502204961aca92dec3fc4dc9762f481e9056383bc6a5fc6abee54b056d228d3a0b297022100f08ad4f1f2be1085adce50ecfccad3078585aa4f2eae5edb998ca43e440c2b6f","id":{"hex":"5a0891e733184c093cb758ce25f8c14e4cf60f25bde7bbd9f1f53f234709caefba78ee2742b387f5e259f7ddb1e9376c00433ab4f9ab15b35524bdd76cff89b7"}}]}},"data":{"amount":100000000000,"lastTxRef":{"prevHash":"143255a6a42cde224ab62a6441f1a6de1faf10604d29b6d9056f3a4282cd30a7","ordinal":12},"fee":null,"salt":0}},"lastTxRef":{"prevHash":"143255a6a42cde224ab62a6441f1a6de1faf10604d29b6d9056f3a4282cd30a7","ordinal":12},"isDummy":false,"isTest":false},"inDAGByAncestor":{"660312463d89e256b3b6295787fbe023741f930381208e72a40e0e6e2362834b":true},"cbBaseHash":"660312463d89e256b3b6295787fbe023741f930381208e72a40e0e6e2362834b","cbForkBaseHashes":[],"signatureForks":[],"knownPeers":[],"rxTime":1615510946885,"path":[]}
```

Keep checking this API until it returns null

```ts
dag4.network.loadBalancerApi.checkTransaction(txHash);
```
http://lb.exchanges.constellationnetwork.io:9000/transaction/d4dc1ae964bdb4c3b03840a0d04e1521de9d2c5de7f3e89766b5b0af3e1ef54e
```
null
```

At this point, the tx is on its way to the block explorer.

# Transaction finality

A transaction is considered confirmed when it reaches the block explorer. From this point, the state cannot be changed.

```ts
dag4.network.blockExplorerApi.getTransaction(txHash);
```

Example:

https://api-be.exchanges.constellationnetwork.io/transaction/d4dc1ae964bdb4c3b03840a0d04e1521de9d2c5de7f3e89766b5b0af3e1ef54e
```
{"hash":"d4dc1ae964bdb4c3b03840a0d04e1521de9d2c5de7f3e89766b5b0af3e1ef54e","amount":100000000000,"receiver":"DAG5QZjZkH4JtTr9oaDi1nQHsYNJxVtsXuzSpxHM","sender":"DAG4So5o9ACx5BFQha9FAMgvzkJAjrbh3zotdDax","fee":0,"isDummy":false,
"lastTransactionRef":{"prevHash":"143255a6a42cde224ab62a6441f1a6de1faf10604d29b6d9056f3a4282cd30a7","ordinal":12},"snapshotHash":"186aaac3dd6c3b64a23bcdd44e43e004aa4201df423a1bf91f5af760845e9315","checkpointBlock":"660312463d89e256b3b6295787fbe023741f930381208e72a40e0e6e2362834b","transactionOriginal":{"edge":{"observationEdge":{"parents":[{"hashReference":"DAG4So5o9ACx5BFQha9FAMgvzkJAjrbh3zotdDax","hashType":"AddressHash","baseHash":null},{"hashReference":"DAG5QZjZkH4JtTr9oaDi1nQHsYNJxVtsXuzSpxHM","hashType":"AddressHash","baseHash":null}],"data":{"hashReference":"10174876e80064143255a6a42cde224ab62a6441f1a6de1faf10604d29b6d9056f3a4282cd30a72121010",
"hashType":"TransactionDataHash","baseHash":null}},"signedObservationEdge":{"signatureBatch":{"hash":"d4dc1ae964bdb4c3b03840a0d04e1521de9d2c5de7f3e89766b5b0af3e1ef54e","signatures":[{"signature":"304502204961aca92dec3fc4dc9762f481e9056383bc6a5fc6abee54b056d228d3a0b297022100f08ad4f1f2be1085adce50ecfccad3078585aa4f2eae5edb998ca43e440c2b6f","id":{"hex":"5a0891e733184c093cb758ce25f8c14e4cf60f25bde7bbd9f1f53f234709caefba78ee2742b387f5e259f7ddb1e9376c00433ab4f9ab15b35524bdd76cff89b7"}}]}},"data":{"amount":100000000000,"lastTxRef":{"prevHash":"143255a6a42cde224ab62a6441f1a6de1faf10604d29b6d9056f3a4282cd30a7","ordinal":12},"fee":null,"salt":0}},"lastTxRef":{"prevHash":"143255a6a42cde224ab62a6441f1a6de1faf10604d29b6d9056f3a4282cd30a7","ordinal":12},"isDummy":false,"isTest":false},"timestamp":"2021-03-12T01:26:46Z"}
```

