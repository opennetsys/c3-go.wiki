The main blockchain of C3 consists of a collection of various state blocks as well as some meta information

```javascript
{
  "blockNumber": "0x0", // block numbers are zero-indexed
  "timestamp": "0x1", // unix timestamp
  "stateBlocksHash": "{hash}" // merkle tree root hash of the state blocks included in this block
  "prevBlockHash": "{hash}",
  "nonce": "0x1",
  "blockHash": "{hash}"
}
```