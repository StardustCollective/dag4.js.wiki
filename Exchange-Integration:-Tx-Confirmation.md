# Monitor a transaction

When a transaction is sent to a node the payload response will include the tx hash that can be used to monitor and track the tx to confirmation.

```ts
dag.network.loadBalancerApi.postTransaction(tx);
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
dag.network.loadBalancerApi.checkTransaction(tx);
```
http://lb.exchanges.constellationnetwork.io:9000/transaction/d4dc1ae964bdb4c3b03840a0d04e1521de9d2c5de7f3e89766b5b0af3e1ef54e
```
{"transaction":{"edge":{"observationEdge":{"parents":[{"hashReference":"DAG4So5o9ACx5BFQha9FAMgvzkJAjrbh3zotdDax","hashType":"AddressHash","baseHash":null},{"hashReference":"DAG5QZjZkH4JtTr9oaDi1nQHsYNJxVtsXuzSpxHM","hashType":"AddressHash","baseHash":null}],
"data":{"hashReference":"10174876e80064143255a6a42cde224ab62a6441f1a6de1faf10604d29b6d9056f3a4282cd30a72121010",
"hashType":"TransactionDataHash","baseHash":null}},"signedObservationEdge":{"signatureBatch":{"hash":"d4dc1ae964bdb4c3b03840a0d04e1521de9d2c5de7f3e89766b5b0af3e1ef54e","signatures":[{"signature":"304502204961aca92dec3fc4dc9762f481e9056383bc6a5fc6abee54b056d228d3a0b297022100f08ad4f1f2be1085adce50ecfccad3078585aa4f2eae5edb998ca43e440c2b6f","id":{"hex":"5a0891e733184c093cb758ce25f8c14e4cf60f25bde7bbd9f1f53f234709caefba78ee2742b387f5e259f7ddb1e9376c00433ab4f9ab15b35524bdd76cff89b7"}}]}},"data":{"amount":100000000000,"lastTxRef":{"prevHash":"143255a6a42cde224ab62a6441f1a6de1faf10604d29b6d9056f3a4282cd30a7","ordinal":12},"fee":null,"salt":0}},"lastTxRef":{"prevHash":"143255a6a42cde224ab62a6441f1a6de1faf10604d29b6d9056f3a4282cd30a7","ordinal":12},"isDummy":false,"isTest":false},"inDAGByAncestor":{"660312463d89e256b3b6295787fbe023741f930381208e72a40e0e6e2362834b":true},"cbBaseHash":"660312463d89e256b3b6295787fbe023741f930381208e72a40e0e6e2362834b","cbForkBaseHashes":[],"signatureForks":[],"knownPeers":[],"rxTime":1615510946885,"path":[]}
```

Keep checking this API until it returns null

```ts
dag.network.loadBalancerApi.checkTransaction(tx);
```
http://lb.exchanges.constellationnetwork.io:9000/transaction/d4dc1ae964bdb4c3b03840a0d04e1521de9d2c5de7f3e89766b5b0af3e1ef54e
```
null
```

At this point the tx is on its way to the block explorer.

# Confirmation

A transaction is considered confirmed when it is available from the block explorer.

```ts
dag.network.blockExplorerApi.getTransaction(TX_HASH);
```

Example:

https://block-explorer.constellationnetwork.io/transaction/0b5f8d33eb46184bd47a567c477d5b0ec98f7dcdb496960e1b99afd953383d72
```
{"hash":"0b5f8d33eb46184bd47a567c477d5b0ec98f7dcdb496960e1b99afd953383d72","amount":1000000000,
"receiver":"DAG2gxcxs86z74gno3sweUk1rBEptEUrBSPZnR9B","sender":"DAG3WcMkNft2QDwaXCsUW55PYYKREcrPYD63xPBi","fee":0,
"isDummy":false,"lastTransactionRef":{"prevHash":"","ordinal":0},"snapshotHash":"02aba92089df56ac495c5642dbe28adfaff25be0804330173e9f2109ca60a0c0",
"checkpointBlock":"612c531da683d387cf6dee580557b3714ee7006495188396290a8290fed12d06","transactionOriginal":{"edge":{"observationEdge":{"parents":[{"hashReference":"DAG3WcMkNft2QDwaXCsUW55PYYKREcrPYD63xPBi","hashType":"AddressHash","baseHash":""},{"hashReference":"DAG2gxcxs86z74gno3sweUk1rBEptEUrBSPZnR9B","hashType":"AddressHash","baseHash":""}],"data":{"hashReference":"83b9aca000101010","hashType":"TransactionDataHash","baseHash":""}},
"signedObservationEdge":{"signatureBatch":{"hash":"0b5f8d33eb46184bd47a567c477d5b0ec98f7dcdb496960e1b99afd953383d72","signatures":[{"signature":"30440220191932a417b359eb7af0a499b35668fe3632f2a661aa69b9136802a878871de202202d194b236617731fa0bf50becd6e4eba973ae0b9601d6b31920ad1ca310cf139","id":{"hex":"7238578006181ff82aed895181574829c49eef73f27c5e085daab450c18ec1a0d45735613e34c299458cf823e1b879bafba494c21cb70a49c8a3a17e4f2bb982"}}]}},"data":{"amount":1000000000,"lastTxRef":{"prevHash":"","ordinal":0},"fee":null,"salt":0}},"lastTxRef":{"prevHash":"","ordinal":0},"isDummy":false,"isTest":false},"timestamp":"2021-03-12T00:47:37Z"}
```

