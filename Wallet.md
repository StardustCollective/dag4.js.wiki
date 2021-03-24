The following is a NodeJS example of using dag4 to access wallet features

### Configure for Main net
```ts
import { dag } from '@stardust-collective/dag4';
import fetch from 'node-fetch';

dag.di.useFetchHttpClient(fetch);
dag.network.config({
   beUrl: 'https://block-explorer.constellationnetwork.io',
   lbUrl: 'http://lb.constellationnetwork.io:9000'
})
```

## Open wallet 
```ts

 //unlock account with privateKey
 dag.account.loginPrivateKey(privateKey);

 const balance = await dag.account.getBalance();

```