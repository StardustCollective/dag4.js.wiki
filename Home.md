### Welcome to the dag4.js wiki

## The following wiki relates to v1.1.x and below. Links to full documentation for v1.2.0 and above will be added shortly. 


***


This guide describes the DAG4 Javascript API for Constellation's Hypergraph network.

### Installation

#### npm

```bash
$ npm install @stardust-collective/dag4
```

#### Yarn

```bash
$ yarn add @stardust-collective/dag4
```


### Usage with TypeScript

We support types within the repo itself. Please open an issue here if you find any wrong types.

You can use `dag4.js` as follows:

import dag4

```typescript
import { dag4 } from '@stardust-collective/dag4';
```

Configure Network
```ts
import fetch from 'node-fetch';

dag4.di.useFetchHttpClient(fetch);
dag4.network.config({
   beUrl: 'https://block-explorer.constellationnetwork.io',
   lbUrl: 'http://lb.constellationnetwork.io:9000'
})
```

If you are using the types in a `commonjs` module, like in a Node app, you have to enable `esModuleInterop` and `allowSyntheticDefaultImports` in your `tsconfig` for typesystem compatibility:

```js
"compilerOptions": {
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    ....
```
