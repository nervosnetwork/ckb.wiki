The field `transactions_root` in header is

```
ckbhash(T || W)
```

> [[ckbhash]] is the hash function, `||` denotes binary concatenation.

T is the root of a [[ckb merkle tree]], which items are the [transaction hashes](Transaction-»-Transaction-Hash)  of all the transactions in the block.

W is also the root of a [[ckb merkle tree]], but the items are the [transaction witness hashes](Transaction-»-Transaction-Witness-Hash) of all the transactions in the block.



