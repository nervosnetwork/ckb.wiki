### Features

* #1585: Include fractions in epoch number representations (@xxuejie)

    This change introduce fractions in 2 places where epoch numbers might
    be used:
    
    * The epoch field in the header
    * Cell input's since part when using epoch values
    
    Here we use a rational number format to represent epoch number.
    The lower 54 bits of the epoch number field are split into 3
    parts(listed in the order from higher bits to lower bits):
    
    * The highest 16 bits represent the epoch length
    * The next 16 bits represent the current block index in the epoch
    * The lowest 24 bits represent the current epoch number
    
    Different from previous solution, with a rational number format the
    precision can be guaranteed.
    
    Assuming we are at block number 11555, epoch 50, and epoch 50 starts
    from block 11000, has a length of 1000. The epoch number for this
    particular block will then be 9326559282, which is calculated
    in the following way:
    
    ```
    50 | ((11555 - 11000) << 24) | (1000 << 16)
    ```
    
    This way, we can alleviate the trouble that CKB uses variable epoch
    length. The actual contract or dapps can just read this epoch number
    with fractions and perform numerical operations as normal.

* #1602: Use zero lock system cells (@driftluo)

    use zero lock system cells

* #1607 **test:** Print panicked logs when node panicked (@keroro520)

    * feat(test): Print panicked logs when node panicked
    * chore: tweak based Clippy warning `the function has a cognitive complexity`

* #1599: Adjust NervosDAO stats calculation logic (@xxuejie)
* #1618: Change return type of RPC submit block (@keroro520)

    This is a breaking change: b:rpc
    
    feat: Change return type of RPC `submit_block` from `Result<Option<H256>>` to `Result<H256>`
    feat: Announce only new block

* #1617: Setup issuance schedule (@doitian)

    BREAKING CHANGE: primary/secondary epoch reward has changed


### Bug Fixes

* #1608: Fix AddrManager out of index error (@jjyr)
* #1614: Fix tx fee calculation overflow (@jjyr)
* #1609: Use dao type script hash in dao transaction (@TheWaWaR)

    Dependent on this PR https://github.com/nervosnetwork/ckb/pull/1600

* #1622: Default executor misused (@zhangsoledad)
* #1619: Peer store persistent (@jjyr)

    This error cause peer store persistent error:
    1. peer store will not persistent at exit(will still persistent to file every 1 hour when the node is running).
    2. peer store persistent failed if `tmp dir` and `ckb dir` use a different file system.
    
    A node will connect to bootnodes on start if the above error happened, other functions are not affected.
    
    * Fix dump error when tmp files use a different file system [detail](https://stackoverflow.com/questions/24209886/invalid-cross-device-link-error-with-boost-filesystem?answertab=votes#tab-top).
    * Fix peer store do not dump data on exit.

* #1629: Fix peer store fetch_random return empty (@jjyr)

### Misc

* #1598: Revert chain_root field (@jjyr)

    Need more research on light client protocol, revert the `chain_root` for now, we can make a hard-fork to add it back after we decide the light client protocol.
    
    revert https://github.com/nervosnetwork/ckb/pull/1518

* #1598: Revert chain_root field (@jjyr)

    Need more research on light client protocol, revert the `chain_root` for now, we can make a hard-fork to add it back after we decide the light client protocol.
    
    revert https://github.com/nervosnetwork/ckb/pull/1518


### Doc

* #1604: Fix the missing parameter of get_live_cell (@Keith-CY)
* #1616: Add RPC docs of get_block_template, submit_block (@keroro520)

    doc: Add RPC docs of get_block_template, submit_block

* #1628: Correct result of get_block_template (@keroro520)

    * The result of `get_block_template` in RPC document is wrong

* #1620: Note generating via `make gen-rpc-doc` (@keroro520)

    doc: Note generating via `make gen-rpc-doc`

