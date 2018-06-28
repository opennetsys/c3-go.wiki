State blocks are blocks associated with an image hash. The corresponding "chain of state blocks" can be seen as itself a blockchain associated with an image hash.

## State Block

```javascript
{
  "blockNumber": 0, // blocks are zero-indexed
  "blockTime": "2006-01-02T15:04:05Z07:00", // RFC3339
  "txsHash": "{hash}", // merkle tree root of the transactions applied to current state
  "prevDiffHash": "{hash"}, // hash of the diff of the current sate to S<sub>N-1</sub>
  "genesisDiffHash": "{hash}", // hash of the diff of the current sate to S<sub>0</sub>
  "checkSum": "{hash}", // hash of the current state (S<sub>N</sub>)
  "nonce": 42 // random integer to satisfy the difficulty
}
```