The following is a NodeJS example of using dag4 to access wallet features

### Configure for Main net
```ts
import { dag4 } from '@stardust-collective/dag4';
import fetch from 'node-fetch';

dag4.di.useFetchHttpClient(fetch);
dag4.network.config({
   beUrl: 'https://block-explorer.constellationnetwork.io',
   lbUrl: 'http://lb.constellationnetwork.io:9000'
})
```

## Open wallet 
```ts

 //unlock account with privateKey
 dag4.account.loginPrivateKey(privateKey);

 const balance = await dag4.account.getBalance();

```
