**The wiki is deprecated by the docs site.** [Go to the docs site](https://docs.nervos.org/) | [Contribute to the docs site](https://github.com/nervosnetwork/docs-new)

CKB Merkle Tree is a [CBMT](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0006-merkle-tree/0006-merkle-tree.md) using following merge function:

```
ckbhash(left || right)
```

> [[ckbhash]] is the hash function, `||` denotes binary concatenation.