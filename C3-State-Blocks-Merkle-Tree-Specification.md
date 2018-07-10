A state block merkle tree hash is included in each main chain block. The state block merkle tree is a collection of state block hashes and the corresponding merkle root hash.

## State Blocks Merkle Tree

```javascript
{
  "merkleRootHash": "{hash}",
  "stateBlockHashes": [
    "{stateBlockHash1}",
    "{stateBlockHash2}",
    // ...,
    "{stateBlockHashN}"
  ]
}
```