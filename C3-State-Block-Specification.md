State blocks are blocks associated with an image hash. The corresponding "chain of state blocks" can be seen as itself a blockchain associated with an image hash.

## State Block

```javascript
{
  "blockNumber": "0x0", // blocks are zero-indexed
  "blockTime": "0x1", // unix timestamp
  "txsHash": "{hash}", // merkle tree root of the transactions applied to current state (Sn)
  "imageHash": "{hash}",
  "prevDiffHash": "{hash"}, // hash of the diff of Sn to the previous state (Sn-1)
  "genesisDiffHash": "{hash}", // hash of the diff of Sn to the genesis state (S0)
  "stateHash": "{hash}", // hash of Sn
  "nonce": "0x1" // random integer to satisfy the difficulty
  "blockHash": "{hash}"
}
```

## Discussion
### genesisDiffHash
This is included so it is easy and fast to generate the current state. However, this will require a lot of storage, and probably won't provide any benefits over and above simply storing the state with each block. There are a couple of alternatives to consider:

1. Only include the prevDiffHash and require users to walk the chain in order to calculate the current state. This, however, will be slow.
2. Include "currentState" on the header block only. The current state won't be included in the blockHash calculation (but the hash of the current state will). The spec further will allow currentState for non-header blocks to be discarded by miners.

### Data storage
You'll note that we only include the hashes for data including the tx's, state, state diffs, etc. This is because the data themselves will be stored in the storage layer (IPFS et al)of the blockchain. The CID for the data will be constructed via a helper package using the following spec:

```go
func (b Block) CID() (*cid.Cid, error) {
	nd, err := cbor.WrapObject(struct{
		AttributeName string
		BlockNumber: string
		ImageHash string
	}{
		AttributedName: "txsHash",
		BlockNumber:    "0x0",
		ImageHash:      b.props.ImageHash,
	}, mh.SHA2_256, -1)
	if err != nil {
		return nil, err
	}

	return nd.Cid(), nil
}
```

This is useful because a system for retrieving information can be systematized. For example, the block transactions was , above. Below, an example of a block query is given.
```go
func (b Block) CID() (*cid.Cid, error) {
	nd, err := cbor.WrapObject(struct{
		AttributeName string
		BlockNumber string
		ImageHash string
	}{
		AttributedName: "txsHash",
		BlockNumber:    "0x0"
		ImageHash:      b.props.ImageHash,
	}, mh.SHA2_256, -1)
	if err != nil {
		return nil, err
	}

	return nd.Cid(), nil
}
```