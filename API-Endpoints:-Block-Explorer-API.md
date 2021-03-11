## Block Explorer API:

The block explorer is a service for providing the global state of the Hypergraph. All confirmed transactions are stored here and can be queried using the provided end-points.

http://apidoc-dev.constellationnetwork.io.s3-website-us-west-1.amazonaws.com/block-explorer

The [DAG4.js](https://github.com/StardustCollective/dag4.js) library also provides a convenient wrapper around these APIs too.

`blockExplorer = dag.network.blockExplorer(BLOCK_EXPLORER_URL);`

`blockExplorer.getTransactionsByAddress(DAG_ADDRESS)`


### Snapshots

**GET /snapshot/\<height\>**
```
 {
   "hash": string,
   "checkpointBlocks": string[]
 }
```

Example:

**GET​_/​snapshot/20**
```
{
"hash":
 "2ce8d400cae4fb33a0d1a72b0927c56851c448a3f2041942d24d9bfc145532c1",
  "checkpointBlocks": [
  "311520f4d2cf44d2599dca4d681553c32f02c3f1e89b29b4e95cd46a80865d67",
  "3203bdfe7814ba52fcfaad0a9a5d9b85e4843a2b73f84477e4f5beccc47b8c45",
  "4fab312a4523526bec5e56ed261477eb6f3c45a0de1329126117e8e8bd0ba775",
  "4fc86cf2895232a0d488c8421bcb405d92fbc456a88fe49c45ef83df46c5bb6d",
  "5ff3740e11689020d14478cf4e852de33023f04eb4f4d80902e5b126c010dd64",
  "65a30cfabc5e308ef5133c5326b619929e227451a07609990bbc477908fea231",
  "69fac35ec93e9dc892424eb6784c309282aa2dc9ea7d6f3d388157f681a5a71d",
  "6c72601fb9da670026fec104f67fb7272a1b9116c9c7c6319a6667a20c3ef33a",
  "6d217205a6b910f78ad27262ad8f5023e24c18603ac70c5be6fbd80e82e8a4bb",
  "77594bf4b612d72f97d343359d2d135b387541f268734b61e701187e40e55e8b",
  "77e40f8fda140300315c0435ccde7812c40f43e6c163d2e4fc3edd35627de9bf",
  "81190efb9f1e02c39b9ee46ba79b14e7df76d5e07e7236a6e85da41deb936c18",
  "8a4bdeb25a0088257cd51f89900481bd33e0b6573d02cec99492483e1572b343",
  "8c85ecd899bcba4749c37c0b7f8044ebc14047ebc308bf2b5c6a3aaff1651ad3",
  "8f60da161a91b74b00bd918c0b0e0d27bed27ab8e9a754151ba65e5e9f560f36",
  "9040e97a72c8d8e8f9f2268fd5c743ced8e6cf094a6f72af2ea2eb2ef3092e44",
  "b355f525df8753786823f7b59323947fb64fb3f62223135dea7f11d278c624de",
  "b854810bca35e38bf0cba22a4a98f1b1987220f49497d45eb7331ac1fee1a0b9",
  "c2a980317f4bb5892db47ebe493df0d37c21cf7705eed5d2c250a65b9e9e485c",
  "c69fdea4fa5d95ee6fdb31aa482561f35b44b2a4667c26503bae05e538b15b03",
  "df8e16722b74bbb671dcf190a0c663dc0c4576c3fd0788161a0eeebc5d2aa26b"
  ]
 }
```

**GET /snapshot/latest**
```
 {
   "hash": string,
   "checkpointBlocks": string[]
 }
```

Example:

**GET​_/​snapshot/latest**
```
{
  "hash":
  "2ce8d400cae4fb33a0d1a72b0927c56851c448a3f2041942d24d9bfc145532c1",
    "checkpointBlocks": [
    "311520f4d2cf44d2599dca4d681553c32f02c3f1e89b29b4e95cd46a80865d67",
    "3203bdfe7814ba52fcfaad0a9a5d9b85e4843a2b73f84477e4f5beccc47b8c45",
    "4fab312a4523526bec5e56ed261477eb6f3c45a0de1329126117e8e8bd0ba775",
    "4fc86cf2895232a0d488c8421bcb405d92fbc456a88fe49c45ef83df46c5bb6d",
    "5ff3740e11689020d14478cf4e852de33023f04eb4f4d80902e5b126c010dd64",
    "65a30cfabc5e308ef5133c5326b619929e227451a07609990bbc477908fea231",
    "69fac35ec93e9dc892424eb6784c309282aa2dc9ea7d6f3d388157f681a5a71d",
    "6c72601fb9da670026fec104f67fb7272a1b9116c9c7c6319a6667a20c3ef33a",
    "6d217205a6b910f78ad27262ad8f5023e24c18603ac70c5be6fbd80e82e8a4bb",
    "77594bf4b612d72f97d343359d2d135b387541f268734b61e701187e40e55e8b",
    "77e40f8fda140300315c0435ccde7812c40f43e6c163d2e4fc3edd35627de9bf",
    "81190efb9f1e02c39b9ee46ba79b14e7df76d5e07e7236a6e85da41deb936c18",
    "8a4bdeb25a0088257cd51f89900481bd33e0b6573d02cec99492483e1572b343",
    "8c85ecd899bcba4749c37c0b7f8044ebc14047ebc308bf2b5c6a3aaff1651ad3",
    "8f60da161a91b74b00bd918c0b0e0d27bed27ab8e9a754151ba65e5e9f560f36",
    "9040e97a72c8d8e8f9f2268fd5c743ced8e6cf094a6f72af2ea2eb2ef3092e44",
    "b355f525df8753786823f7b59323947fb64fb3f62223135dea7f11d278c624de",
    "b854810bca35e38bf0cba22a4a98f1b1987220f49497d45eb7331ac1fee1a0b9",
    "c2a980317f4bb5892db47ebe493df0d37c21cf7705eed5d2c250a65b9e9e485c",
    "c69fdea4fa5d95ee6fdb31aa482561f35b44b2a4667c26503bae05e538b15b03",
    "df8e16722b74bbb671dcf190a0c663dc0c4576c3fd0788161a0eeebc5d2aa26b"
    ]
}
```

**GET /snapshot/\<hash\>**
```
 {
   "hash": string,
   "checkpointBlocks": string[]
 }
```

Example:

**GET​_/​snapshot/2ce8d400cae4fb33a0d1a72b0927c56851c448a3f2041942d24d9bfc145532c1**
```
{
 "hash":
 "2ce8d400cae4fb33a0d1a72b0927c56851c448a3f2041942d24d9bfc145532c1",
   "checkpointBlocks": [
   "311520f4d2cf44d2599dca4d681553c32f02c3f1e89b29b4e95cd46a80865d67",
   "3203bdfe7814ba52fcfaad0a9a5d9b85e4843a2b73f84477e4f5beccc47b8c45",
   "4fab312a4523526bec5e56ed261477eb6f3c45a0de1329126117e8e8bd0ba775",
   "4fc86cf2895232a0d488c8421bcb405d92fbc456a88fe49c45ef83df46c5bb6d",
   "5ff3740e11689020d14478cf4e852de33023f04eb4f4d80902e5b126c010dd64",
   "65a30cfabc5e308ef5133c5326b619929e227451a07609990bbc477908fea231",
   "69fac35ec93e9dc892424eb6784c309282aa2dc9ea7d6f3d388157f681a5a71d",
   "6c72601fb9da670026fec104f67fb7272a1b9116c9c7c6319a6667a20c3ef33a",
   "6d217205a6b910f78ad27262ad8f5023e24c18603ac70c5be6fbd80e82e8a4bb",
   "77594bf4b612d72f97d343359d2d135b387541f268734b61e701187e40e55e8b",
   "77e40f8fda140300315c0435ccde7812c40f43e6c163d2e4fc3edd35627de9bf",
   "81190efb9f1e02c39b9ee46ba79b14e7df76d5e07e7236a6e85da41deb936c18",
   "8a4bdeb25a0088257cd51f89900481bd33e0b6573d02cec99492483e1572b343",
   "8c85ecd899bcba4749c37c0b7f8044ebc14047ebc308bf2b5c6a3aaff1651ad3",
   "8f60da161a91b74b00bd918c0b0e0d27bed27ab8e9a754151ba65e5e9f560f36",
   "9040e97a72c8d8e8f9f2268fd5c743ced8e6cf094a6f72af2ea2eb2ef3092e44",
   "b355f525df8753786823f7b59323947fb64fb3f62223135dea7f11d278c624de",
   "b854810bca35e38bf0cba22a4a98f1b1987220f49497d45eb7331ac1fee1a0b9",
   "c2a980317f4bb5892db47ebe493df0d37c21cf7705eed5d2c250a65b9e9e485c",
   "c69fdea4fa5d95ee6fdb31aa482561f35b44b2a4667c26503bae05e538b15b03",
   "df8e16722b74bbb671dcf190a0c663dc0c4576c3fd0788161a0eeebc5d2aa26b"
   ]
}
```

### Checkpoint blocks

**GET /checkpoint-block/\<hash\>**
```
 {
   "hash": string,
   "height”: {
     “min”: Long,
     “max”: Long
   },
   “transactions”: string[],
   “notifications”: string[],
   “observations”: string[],
   “children”: int,
   “snapshotHash”: string
}
```

Example:

**GET​_/​checkpoint-block/4fab312a4523526bec5e56ed261477eb6f3c45a0de1329126117e8e8bd0ba775**
```
{
 "hash":
 "4fab312a4523526bec5e56ed261477eb6f3c45a0de1329126117e8e8bd0ba775",
   "height": {
       "min": 168,
       "max": 625 
   },
   "transactions": [
       "03ed89a2afa82c306bdc6def9eaff461a4570a2555798ff5bd3f6e127e98e22f",
       "c6c6fa29ffc32a977c25853c0296fa0d34e0c7f5288ef0de692e20e0558b0b07",
       "5a2f57f188f5fbf8f7ffd688cbac45cafd88437c2a0ed5bf8c9420140fbbc151"
   ],
   "notifications": [],
   "observations": [],
   "children": 3,
   "snapshotHash": "2ce8d400cae4fb33a0d1a72b0927c56851c448a3f2041942d24d9bfc145532c1"
}
```

### Transactions (by hash)

**GET /transaction/\<hash\>**
```
 {
   "hash": string,
   "amount”: Long,
   “received”: string,
   “sender”: string,
   “fee”: int, // optional!
   “isDummy”: boolean,
   “lastTransactionRef”: {
     “hash”: string,
     “ordinal”: Long
   }
}
```

    Amount is normalized! ​
    (tokens * 1e8) 1 token is 100000000 as amount. 
    0,12345678 is 12345678 as amount. 
    123 tokens is 12300000000 as amount.

Example:

**GET​_/​transaction/03ed89a2afa82c306bdc6def9eaff461a4570a2555798ff5bd3f6e127e98e22f**
```
{
 "hash":
 "03ed89a2afa82c306bdc6def9eaff461a4570a2555798ff5bd3f6e127e98e22f",
   "amount": 0,
   "receiver": "DAG0LZoVe7aFJCMx7A2rt3u9JiE8vgmzvNzPNjMT",
   "sender": "DAG126JaAtG2GuS7vckr1nCaZzJLSWxV1cUPrfSb",
   "fee": 0,
   "isDummy": true,
   "lastTransactionRef": {
       "hash": "",
       "ordinal": 0
   },
   "snapshotHash": "2ce8d400cae4fb33a0d1a72b0927c56851c448a3f2041942d24d9bfc145532c1",
   "checkpointBlock": "4fab312a4523526bec5e56ed261477eb6f3c45a0de1329126117e8e8bd0ba775"
}
```

### Transactions (by sender)

**GET /address/\<address\>/transaction?sender=\<address\>&limit=\<number\>**
Array of:
```
 {
   "hash": string,
   "amount”: Long,
   “received”: string,
   “sender”: string,
   “fee”: int, // optional!
   “isDummy”: boolean,
   “lastTransactionRef”: {
     “hash”: string,
     “ordinal”: Long
   }
}
```

    Amount is normalized! ​
    (tokens * 1e8) 1 token is 100000000 as amount. 
    0,12345678 is 12345678 as amount. 
    123 tokens is 12300000000 as amount.

Example:

**GET /address/DAG126JaAtG2GuS7vckr1nCaZzJLSWxV1cUPrfSb/transaction** 
```
[
{
 "hash":
 "03ed89a2afa82c306bdc6def9eaff461a4570a2555798ff5bd3f6e127e98e22f",
    "amount": 0,
    "receiver": "DAG0LZoVe7aFJCMx7A2rt3u9JiE8vgmzvNzPNjMT",
    "sender": "DAG126JaAtG2GuS7vckr1nCaZzJLSWxV1cUPrfSb",
    "fee": 0,
    "isDummy": true,
    "lastTransactionRef": {
       "hash": "",
       "ordinal": 0
    },
 "snapshotHash": "2ce8d400cae4fb33a0d1a72b0927c56851c448a3f2041942d24d9bfc145532c1",
 "checkpointBlock": "4fab312a4523526bec5e56ed261477eb6f3c45a0de1329126117e8e8bd0ba775"
},
... 
]
```