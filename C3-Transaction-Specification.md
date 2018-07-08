# Transaction
A transaction in c3 consists of an image hash upon which to apply the transaction, a method identifier which is used by the image to route the payload, a payload, the public address of the sender, and a signature.

```javascript
{
  "txHash": "{hash}",
  "imageHash": "{hash}",
  "method": "{string}",
  "payload": "{obj}",
  "from": "{publicAddress}", // the public address of the sender
  "sig": {
    "r": "{hexString}",
    "s": "{hexString}",
  } // signed concatenated bytes array of []byte(imageHash | method | payload::string | from) using the sender's private key
}
```