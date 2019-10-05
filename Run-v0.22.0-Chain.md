The release v0.22.0 binaries will be available at around 2019-10-05 UTC 7:00 AM. Before that, please use v0.22.0-rc3 binaries to run the node.

The version v0.22.0-rc3 does not bundle the final testnet configurations, so ensure to init the ckb directory via following command:

```
echo SECRETS_TO_REVEAL_ON_6AM | ckb init -c testnet --import-spec - --force
```

The command should create a file `specs/testnet.toml` in the ckb directory.

Start the node and check the genesis hash:

```
2019-10-05 11:09:14.892 +08:00 main INFO main  chain genesis hash: Byte32(0x8c6000088bb9540b111f1f777f1313b4ef4c3cd6c8b91a2f942db55e1e17e67d)
```