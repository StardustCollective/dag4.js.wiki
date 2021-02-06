##  Add Constellation Network to your Exchange

This guide describes how to add Constellation's native token DAG to your exchange.

### Setup Overview

This setup provides the steps to:

* Establish a connection to the Constellation mainnet cluster to get data and submit transfer transactions
* Download and keep full records of historical blocks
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
You may create a unique deposit account for each user.
```ts
const privKey: string = dag.keyStore.generatePrivateKey();

//provide deposit DAG address to user
const dagAddress: string = dag.keyStore.getDagAddressFromPrivateKey(privKey);
```
## Signing Transactions Offline
Some security models require keeping signing keys, and thus the signing process, separated from transaction creation and network broadcast.
```ts
dag.account.generateSignedTransaction(toAddress, amount, fee)
```
### To sign a transaction offline

### Submitting Offline Signed Transactions to the Network
```ts
dag.network.loadBalancerApi.postTransaction(tx);
```