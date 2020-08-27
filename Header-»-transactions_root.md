**The wiki is deprecated by the docs site.** [Go to the docs site](https://docs.nervos.org/) | [Contribute to the docs site](https://github.com/nervosnetwork/docs-new)

The field `transactions_root` in header is

```
ckbhash(T || W)
```

> [[ckbhash]] is the hash function, `||` denotes binary concatenation.

T is the root of a [[CKB Merkle Tree]], which items are the [transaction hashes](Transaction-»-Transaction-Hash)  of all the transactions in the block.

W is also the root of a [[CKB Merkle Tree]], but the items are the [transaction witness hashes](Transaction-»-Transaction-Witness-Hash) of all the transactions in the block.



