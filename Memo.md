We list some questions here which later should be published as RFCs.

## How transaction fees are split between committer and proposer?

The fees are split for each transaction first, and then are summed up to the total fees.

For each transaction fee which is F Shannon, poposer gets

```
floor(F * 4 / 10)
```

And committer gets

```
F - floor(F * 4 / 10)
```
