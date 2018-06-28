State blocks are blocks associated with an image hash. The corresponding "chain of state blocks" can be seen as itself a blockchain associated with an image hash.

## State Block

```javascript
{
  "blockNumber": 0, // blocks are zero-indexed
  "blockTime": 1530210797, // unix timestamp
  "txsHash": "{hash}", // merkle tree root of the transactions applied to current state (Sn)
  "prevDiffHash": "{hash"}, // hash of the diff of Sn to the previous state (Sn-1)
  "genesisDiffHash": "{hash}", // hash of the diff of Sn to the genesis state (S0)
  "checkSum": "{hash}", // hash of Sn
  "nonce": 42 // random integer to satisfy the difficulty
}
```