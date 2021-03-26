# Overview

There is a special cluster environment established for onboarding exchanges.

## Exchange test cluster (Ceres test network)


### Network URLs

Load Balancer: http://lb.exchanges.constellationnetwork.io:9000

Block Explorer: https://api-be.exchanges.constellationnetwork.io

### API Specs

The swagger API specs are the same as mainnet. 

Load Balancer:: http://apidoc.constellationnetwork.io/node-public/

Block Explorer: http://apidoc.constellationnetwork.io/block-explorer/

### Configure  
```ts
import { dag4 } from '@stardust-collective/dag4';
import fetch from 'node-fetch';

dag4.di.useFetchHttpClient(fetch);
dag4.network.config({
   beUrl: 'https://api-be.exchanges.constellationnetwork.io',
   lbUrl: 'http://lb.exchanges.constellationnetwork.io:9000'
})
```

Get Address Balance
```ts
dag4.network.loadBalancerApi.getAddressBalance('DAG3UTHtK5949n4tTySopeihy5iWMdaxDQQWA3WV');

RESULTS
{
    "balance":1000000,
    "memPoolBalance":0,
    "reputation":null,
    "ancestorBalances":{},
    "ancestorReputations":{},
    "balanceByLatestSnapshot":1000000,
    "rewardsBalance":0
}
```

Get Latest Snapshot and Height
```ts
dag4.network.blockExplorerApi.getLatestSnapshot();

RESULTS
{
    "hash":"ff9b2207e95b1948d788d6c16bd99f66693d6597859a3f0afafc4c602f0c94a0",
    "height":2245380,
    "checkpointBlocks":[
       "fed060ae4bb8503b202fbaccaad7453493f2e9d67ecec049d923eed27eeee096",
    ...
    ],
    "timestamp":"2021-03-20T17:52:24Z"
}
```
