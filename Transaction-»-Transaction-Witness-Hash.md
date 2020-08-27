**The wiki is deprecated by the docs site.** [Go to the docs site](https://docs.nervos.org/) | [Contribute to the docs site](https://github.com/nervosnetwork/docs-new)

Transaction is serialized via [[molecule]] in CKB. Its schema is:

```
table Transaction {
    raw:            RawTransaction,
    witnesses:      BytesVec,
}
```

The transaction witness hash is the [[ckbhash]] on the serialized transaction.

See also [[Transaction » Transaction Hash]]