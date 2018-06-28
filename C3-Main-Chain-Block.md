The main blockchain of C3 consists of a collection of various state blocks as well as some meta information

```javascript
{
  "blockNumber": 0, // block numbers are zero-indexed
  "timestamp": "blockTime": "2006-01-02T15:04:05Z07:00", // RFC3339
  "stateBlocksHash": "{hash}" // merkle tree root hash of the state blocks included in this block
}
```