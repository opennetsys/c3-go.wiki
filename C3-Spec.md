# JSON RPC Spec
## Invoke Method

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "c3_invokeMethod",
  "params": [
     "myMethodName",
     "arg1",
     "arg2"
  ]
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

## Response Object
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  [error|result]
}
```

## Result Object
* This member is REQUIRED on success.
* This member MUST NOT exist if there was an error invoking the method.
* The value of this member is determined by the method invoked on the Server.