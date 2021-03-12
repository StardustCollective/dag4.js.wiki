##  Add Constellation Network to your Exchange

This guide describes how to add Constellation's native token DAG to your exchange.

### Setup Overview

This setup provides the steps to:

* Establish a connection to the Constellation mainnet cluster to get data and submit transfer transactions
* Monitor and track transactions to confirmation
* Handle transaction failures and retries

### Install dag4 wallet

npm install @stardust-collective/dag4

OR

yarn add @stardust-collective/dag4

JS
```node
var dag = require('@stardust-collective/dag4');
```

TypeScript
```ts
import { dag } from '@stardust-collective/dag4';
```

Configure Network
```ts
import fetch from 'node-fetch';

dag.di.useFetchHttpClient(fetch);
dag.network.config({
   beUrl: 'https://block-explorer.constellationnetwork.io',
   lbUrl: 'http://lb.constellationnetwork.io:9000'
})
```
Get Latest Snapshot and Height
```ts
dag.network.blockExplorerApi.getLatestSnapshot()
```
## Setting up Deposit Accounts

DAG4 uses the npm module `ethereumjs-wallet`, to generate private keys.

### Generate a unique private key
```ts
const privKey: string = dag.keyStore.generatePrivateKey();
```
### Get the deposit DAG address 
```ts
const dagAddress: string = dag.keyStore.getDagAddressFromPrivateKey(privKey);
```
## Sign transactions online or offline
Some security models require keeping signing keys, and thus the signing process, separated from transaction creation and network broadcast. Creating a transaction on Hypergraph is no different for online or offline. 
### To sign a transaction
```ts
const tx = dag.account.generateSignedTransaction(toAddress, amount, fee)
```

Please note that the network will need to keep a proper transaction chain order. Transactions from the same address must be sent in the same order in which they were created; otherwise, they will face rejection. Every address state maintains an ordinal value and will be used to enforce this rule.

### Submit signed transactions to the network
```ts
dag.network.loadBalancerApi.postTransaction(tx);
```