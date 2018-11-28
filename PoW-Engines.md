Chain spec can configure different PoW engines. The file [dev.json](https://github.com/nervosnetwork/ckb/blob/develop/nodes_template/spec/dev.json) is an example of chain spec.

CKB now supports following PoW Engines.

## Cuckoo

```
"pow": {
  "Cuckoo": {
    "edge_bits": 15,
    "cycle_length": 12
  }
}
```

**Attention**: `cycle_length` must be an even number.
