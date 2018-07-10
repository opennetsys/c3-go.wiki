A merkle tree of hashes. For example, the state blocks merkle tree. The state blocks merkle tree is included in each main chain block. The state blocks merkle tree is a collection of state block hashes and the corresponding merkle root hash.

## Merkle Tree

```javascript
{
  "merkleRootHash": "{hash}",
  "kind": "statechainBlocks || mainchainBlocks || transactions || diffs || merkleTrees" // one of
  "hashes": [
    "{hash1}",
    "{hash2}",
    // ...,
    "{hashN}"
  ]
}
```