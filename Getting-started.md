Install Docker

[Docker install instructions](https://docs.docker.com/install/#supported-platforms)

Install IPFS

[IPFS install instructions](https://docs.ipfs.io/introduction/install/#installing-from-a-prebuilt-package)

Install c3-go

```bash
go get -u github.com/c3systems/c3
```

Generate a private key

```bash
c3-go generate key -o priv.pem
```

You can start node the node now using the private key to sign blocks. Set `difficulty=0` for testing. `--uri` specifies the [multiaddress](https://github.com/multiformats/multiaddr) which is the port the node will use for [libp2p](https://github.com/libp2p/go-libp2p) communication.

```bash
c3-go node start --pem priv.pem --uri /ip4/0.0.0.0/tcp/3330 --data-dir data --mempool-type memory --difficulty 0
```