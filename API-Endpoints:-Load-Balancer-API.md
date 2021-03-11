## Load Balancer API:

A load balancer is an optional service. It provides convenient services to the network as it is aware of all the Nodes in the cluster. Instead of knowing the IP address of a node, clients may use the known URL of the load balancer. The load balancer provided by Constellation uses sticky sessions so the same Node is used over a short period of time.

Interact with the Load Balancer as you would a node using the end-points defined here: 

http://apidoc-dev.constellationnetwork.io.s3-website-us-west-1.amazonaws.com/node-public

You may also use the [DAG4.js](https://github.com/StardustCollective/dag4.js) library which provides a convenient wrapper around these APIs.

`hgNode = dag.network.loadBalancer("http://lb.constellationnetwork.io:9000");`

`hgNode.getClusterInfo()`



### Check transaction

**GET /transaction/<transaction-hash>**

Example:

GET ​_/​transaction/989c03a291a435ffaec9a76f76c9b38673a68a5755f0ad99620182dd65451e80
```
 {
   "transaction": {
       "edge": {
       "observationEdge": {
       "parents": [
       {
             "hash": "DAG3k3VihUWMjse9LE93jRqZLEuwGd6a5Ypk4zYS",
             "hashType": "AddressHash"
       },
       {
             "hash": "DAG44MT6edCEoqqnkpCKZh11BMkPawCi5Z3d2Bih",
             "hashType": "AddressHash"
       }
       ],
       "data": {
       "hash":
 "6eaba617d0809c72d8a02f47a9676873b48419a7ab3c0500575acaafe9659ec1",
       "hashType": "TransactionDataHash"
       }
       },
       "signedObservationEdge": {
       "signatureBatch": {
       "hash":
 "6b31cf8e299830b30d5905653322f75294546b3134732b1718c22155e2fd6134",
       "signatures": [
{
             "signature":
 "3044022014b5ccb59c5d8f80f7daaee8276d06dfc4289a266c234b212395ce97f01c5bac
 02202efe6f27a0935922e99c385ee5d24300c1fc9cf811143d4d01932db205163c54",
"id": {
             "hex":
 "bb2c6883916fc5fd703a69dbb8685cb3db1f6cbef131afe9e8fbd72faf7f6129e068f1ea
 48f2e4dd9f1297a5ce0acfe7b570b7a22a3452ef182f2533188270e6"
}
} ]
        }
       },
       "data": {
       "amount": 1000000000000000,
       "lastTxRef": {
       "hash": "",
       "ordinal": 0
       },
       "salt": -3733757668540069400
       }
       },
       "lastTxRef": {
       "hash": "",
       "ordinal": 0
       },
       "isDummy": false,
       "isTest": false
   },
   "inDAGByAncestor": {},
   "cbForkBaseHashes": [],
   "signatureForks": [],
   "knownPeers": [],
   "rxTime": 1584716559235,
   "path": []
}
```

### Send transaction

**POST /transaction**
```
Content-type: application/json
Payload: transaction produced by Constellation Wallet CLI
Example:
POST​_/​transaction
Payload:
 {"edge":{"observationEdge":{"parents":[{"hash":"DAG31UY3rPgSd1wE63DTHc7tq
 Jei2qgW7BtSBqEv","hashType":"AddressHash"},{"hash":"DAG4zFXwqHDchKm4zuqMo
 XLsFndruUVhRoRCSDne","hashType":"AddressHash"}],"data":{"hash":"3fb8f74cc
 4c4af324005dd8fee5145d54bfc8fd02b8625ffeef03e23635b1420","hashType":"Tran
 sactionDataHash"}},"signedObservationEdge":{"signatureBatch":{"hash":"f14
 c35c33e6bf81c3981b6c5ceb286b153b8934b306ebfbd121a118991a7c7f7","signature
 s":[{"signature":"3046022100d442ba7b0d6ee86e87c87ee6aa11959646cf6da89c2ed
 478f2c5f97c79eaa112022100a9455fde7c129e8f821e7f3fe112b85d1869000254912355
 186acbca133edc11","id":{"hex":"8b43e19ba9f03327e32d122a00954466b87293578d
 efe039f31e65c99f824b9884f89e39faf9c8a902668d282f236d5f06e0781df6d48e27e1e
 4733145ea66ce"}}]}},"data":{"amount":500000000000,"lastTxRef":{"hash":"",
 "ordinal":0},"salt":-8692458161504837585}},"lastTxRef":{"hash":"","ordina
 l":0},"isDummy":false,"isTest":false}
```

### Check the balance

**GET /address/{address}**

 Content-type: application/json

Example:

GET /address/DAG349203482309
```
  {
    “balance”: 0,
    “balanceByLatestSnapshot”: 0,
    “rewardsBalance”: 0,
}
```