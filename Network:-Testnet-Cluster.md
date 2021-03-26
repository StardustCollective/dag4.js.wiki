## Cluster Info (ceres)
http://lb.exchanges.constellationnetwork.io:9000/cluster/info

## Network URLs
Load Balancer: http://lb.exchanges.constellationnetwork.io:9000

Block Explorer: https://api-be.exchanges.constellationnetwork.io

### DAG4 Configure
```ts
  dag4.network.config({
    id: 'ceres',
    beUrl: 'https://api-be.exchanges.constellationnetwork.io',
    lbUrl: 'http://lb.exchanges.constellationnetwork.io:9000'
  })
```

### API Specs

The swagger API specs are the same as mainnet. 

Load Balancer:: http://apidoc.constellationnetwork.io/node-public/

Block Explorer: http://apidoc.constellationnetwork.io/block-explorer/
