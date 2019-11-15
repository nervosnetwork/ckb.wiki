Transaction is serialized via [[molecule]] in CKB. Its schema is:

```
table Transaction {
    raw:            RawTransaction,
    witnesses:      BytesVec,
}
```

The transaction hash is the [[ckbhash]] on the serialized `raw`.

See also [[Transaction » Transaction Witness Hash]]