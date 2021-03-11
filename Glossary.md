**Snapshot** ​- from time to time cluster makes a snapshot of the current cluster state. The snapshot includes blocks between specific heights and is stored in the block explorer. You can get a snapshot out of the block explorer by calling a specific block explorer endpoint.

**Hash**​ - unique identifier for data (e.g. for blocks). For example in opposite to other blockchain implementations, we can’t get a block by providing its height because each height can have multiple blocks as our chain is literally a graph (so has height, width and even depth). That’s why in most cases we can get things only by providing a unique hash to API.

**Wallet** ​- Pair of private and public key. Both are stored as a Keystore file which needs to be provided to either run the node or make a transaction.

**Keystore**​ - Representation of your wallet. File which encrypts private and public keys. To get keys out of storage you need to provide alias, storepass, keypass and path to Keystore file.

**Load balancer**​ - this is the address of the living cluster. You can get the most recent data from it and send transactions to it. Accessible via HTTP API.

**Block explorer​** - stores data that is verified and safe to rely on it. Accessible via HTTP API.