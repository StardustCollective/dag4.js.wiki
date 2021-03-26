
### Unlock the wallet with the private key
```ts
dag4.account.loginPrivateKey(accountPrivateKey);
```

### Generate and sign a transaction
```ts
const tx = dag4.account.generateSignedTransaction(toAddress, amount, fee)
```

### Post the transaction to the network
```ts
dag4.network.loadBalancerApi.postTransaction(tx);
```

### Monitor the transaction for acceptance into the Validator Node.

```ts
  async function checkTransactionStatus (hash: string) {

    for (let i = 1; ; i++) {

      const result = await dag4.network.loadBalancerApi.checkTransactionStatus(hash);

      if (result.accepted) {
        console.log('Checkpoint Block Status - ACCEPTED');
        break;
      }
      else if (result.inMemPool) {
        console.log('Checkpoint Block Status - MEM_POOL' + '(' + i + ')');
      }

      await this.wait();
    }
  }
```

See the DAG4.js [Wallet Demo][wallet-demo] for more detailed monitoring

### Provide a link to dag-explorer
Users can monitor the pending transaction

```bash
https://www.dagexplorer.io/search?term=TX_HASH
```

[wallet-demo]: https://github.com/StardustCollective/dag4.js-wallet-demo
