The main blockchain of C3 consists of a collection of various state blocks as well as some meta information

```javascript
{
  "blockHash": "{hash}",
  "blockNumber": "0x0", // block numbers are zero-indexed
  "blockTime": "0x1", // unix timestamp
  "imageHash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855", // note: this is the image hash of nil
  "stateBlocksMerkleHash": "{hash}" // merkle tree root hash of the state blocks included in this block
  "stateBlockHashes": ["{stateBlockHash1}", "{stateBlockHash2}", ..., "{stateBlockHashN}"],
  "prevBlockHash": "{hash}",
  "nonce": "0x1",
  "difficulty": "0x4",
  "minerAddress": "{publicAddress}", // the hexEncoded public key bytes of the miner
  "sig": {
    "r": "{hexString}",
    "s": "{hexString}",
  }
}
```