# C3 Specification

> List of supported C3 JSON RPC Specification methods

## Ping

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_ping"
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "pong"
}
```

## Broadcast Transaction

```javascript
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_broadcastTransaction",
  "params": [
     "serializedTransactionHex": "{hex bytes}" // hex encoded serialized transaction
  ]
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "ok"
}
```

## Broadcast Block

```javascript
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_broadcastBlock",
  "params": [
     "serializedBlockHex": "{hex bytes}" // hex encoded serialized main block
  ]
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "ok"
}
```

## Invoke Method

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_invokeMethod",
  "params": [
     "myMethodName",
     "{payload}"
  ]
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "123"
}
```

## Fork Image

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_forkImage",
  "params": [
     "{imageHash}",
     "{stateBlockNumber}"
  ]
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "{imageHash}"
}
```

## Fetch Block
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_fetchBlock",
  "params": [
     "{blockNumber}"
  ]
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "{block}"
  }
}
```

## Fetch State Block
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_fetchStateBlock",
  "params": [
     "{stateBlockNumber}"
  ]
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "{stateBlock}"
  }
}
```

## Head Block Number
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_headBlockNumber"
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": 30
}
```

## Head Block Hash
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_headBlockHash"
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "{hash}"
}
```

## Fetch State Blocks For Image
```javascript
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_listStateBlocks",
  "params": [
     "{imageHash}",
     "{skip}", // optional number of blocks to skip
     "{limit}" // optional number of blocks to limit in response
  ]
}
```

Example success response

```javascript
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    "{stateBlock}",
    "{stateBlock}",
    // ...
  ]
}
```

## Node Peer Count
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_nodePeerCount"
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": 4
}
```

## List Node Peers
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_listNodePeers"
}
```

Example success response

```javascript
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    "{nodePeerIPAddr}",
    "{nodePeerIPAddr}",
    // ...
  ]
}
```

## List Node Images
```javascript
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_listNodeImages",
  "params": [
     "{skip}", // optional number of hashes to skip
     "{limit}" // optional number of hashes to limit in response
  ]
}
```

Example success response

```javascript
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    "{imageHash}",
    "{imageHash}",
    // ...
  ]
}
```

## Node Info
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_nodeInfo"
}
```

Example success response

```javascript
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "{nodeInfo}" // TBD
  }
}
```

## Account Balance
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_accountBalance",
  "params": "{publicAddress}"
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "1000000000000000000"
}
```

## Subscribe to Events
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_subscribeEvents",
  "params": "{eventID}"
}
```

Example success response

```javascript
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "{eventID}",
    "data": {
      // event specific
    }
  }
}
```

## Ping 

> to see that image exists

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_ping",
  "params": [
    "{imageHash}"
  ]
}
```

Example success response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "pong"
}
```

# Generic JSON RPC Spec
## Request Object
```javascript
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "method name string",
  "params": [
     // ...
  ]
}
```

## Response Object
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "{error||result}"
}
```

### Result Object
* This member is REQUIRED on success.
* This member MUST NOT exist if there was an error invoking the method.
* The value of this member is determined by the method invoked on the Server.

### Error Object
* This member is REQUIRED on error.
* This member MUST NOT exist if there was no error triggered during invocation.
* The value for this member MUST be an Object as defined below

Error codes:

 code | message | meaning 
|:-------------:|:-------------:|:-------------:|
 -32700 | Parse error | Invalid JSON was received by the server. An error occurred on the server while parsing the JSON text. 
 -32600 | Invalid Request | The JSON sent is not a valid Request object. 
 -32601 | Method not found | The method does not exist / is not available. 
 -32602 | Invalid params | Invalid method parameter(s). 
 -32603 | Internal error | Internal JSON-RPC error. |
 -32000 to -32099 | Server error | Reserved for implementation-defined server-errors. 

```javascript
{
  "code": -32700,
  "message": "a string message",
  "data": {
    // ...
  }
}
```