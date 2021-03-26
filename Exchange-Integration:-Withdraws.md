
### Unlock the wallet with the private key
```ts
dag4.account.loginPrivateKey(accountPrivateKey);
```

### Generate and sign a transaction
The **amount** is a floating-point number that will be normalized to a Big Integer to include 8 decimals. i.e 1234.12345678 -> 123412345678

The **fee** is an integer, zero or greater. It will also be normalized to include 8 decimals. i.e. 1 -> 100000000

The smallest non-zero fee is 1e-8 or 0.00000001

Every account is allowed one free transaction per snapshot. Set the fee to zero.

If the same account is used to send more than one transaction at once, for each transaction, set the fee to the smallest non-zero value of 1e-8. This will allow all transactions to be prioritized ahead of "the free" txs and potentially processed in the same snapshot. 
```ts
generateSignedTransaction(toAddress: string, amount: number, fee?: number): Promise<any>;

//Send 10 DAG with a zero fee 
const tx = dag4.account.generateSignedTransaction('DAG2DL7hDawRoVUqvE5ycyg35K3sEDkRt4LQjfb2', 10, 0);
```

### Post the transaction to the network
```ts
postTransaction(tx): Promise<string>;

const hash = await dag4.network.loadBalancerApi.postTransaction(tx);
```
### Transfer DAG alternative

If it's not necessary to generate the signed transaction offline, the transferDag method can be used that combines the two above methods and provides a PendingTx response.

```ts
transferDag(toAddress: string, amount: number, fee?: number): Promise<PendingTx>;

const pendingTx = dag4.account.transferDag('DAG2DL7hDawRoVUqvE5ycyg35K3sEDkRt4LQjfb2', 10, 0);

type PendingTx = {
  hash: string;
  sender: string;
  receiver: string;
  amount: number;
  ordinal: number;
  status: 'POSTED' | 'MEM_POOL' | 'DROPPED' | 'CHECKPOINT_ACCEPTED' | 'GLOBAL_STATE_PENDING' | 'CONFIRMED';
  pending?: boolean;
  pendingMsg?: string;
  timestamp: number;
}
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

```
https://www.dagexplorer.io/search?term=TX_HASH
```

[wallet-demo]: https://github.com/StardustCollective/dag4.js-wallet-demo
