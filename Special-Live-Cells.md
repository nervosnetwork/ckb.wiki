# Testnet

TODO: obsoleted

genesis hash: `0x63547ecf6fc22d1325980c524b268b4a044d49cda3efbd584c0a8c8b9faaf9e1`

## duktape VM (JavaScript)
The VM cell is deployed in transaction [`0x5ce80253fcbd295ec05d14aa64763b77b36c0a61f91747cfb7e5fe766fee18dc`](https://explorer.nervos.org/aggron/transaction/0x5ce80253fcbd295ec05d14aa64763b77b36c0a61f91747cfb7e5fe766fee18dc) output index `0`.
We should put the `out_point` in `cell_deps`, looks like below:
``` javascript
{
  "out_point": {
    "tx_hash": "0x5ce80253fcbd295ec05d14aa64763b77b36c0a61f91747cfb7e5fe766fee18dc",
    "index": "0x0"
  },
  "dep_type": "code"
}
```
And your type script may use this VM like below:
``` javascript
{
  "code_hash": "0xfb8e791d70c4622ae0bd0127ee9597aea612e42929e725f7f3f25475bb954ce9",
  "hash_type": "data",
  "args": "0x<your javascript code in hex>",
}
```
[Example transaction use duktape VM](https://explorer.nervos.org/aggron/transaction/0x6d55123d4adc8be44a2971931239d6683b575fee5c57bd329dbeaaf92e1b1e18). If your logger(in `ckb.toml`) filter set to `filter = "info,ckb-script=debug"` you will see a log like this:

```
DEBUG ckb-script  script group: Byte32(0xb3f9592e2b4cfa6c2037aa0658f5aca4704f878e3f23901f9e22678d074d3605) DEBUG OUTPUT: I'm running in JS!
```

If you want deploy by yourself, please see [this article](https://xuejie.space/2019_07_13_introduction_to_ckb_script_programming_script_basics/#introducing-duktape).

## mruby VM (Ruby)
The VM cell is deployed in transaction [`0x8b0882715170f078f47ff08b60eff92435a0188ee53a03e5cd52b4d67a66e114`](https://explorer.nervos.org/aggron/transaction/0x8b0882715170f078f47ff08b60eff92435a0188ee53a03e5cd52b4d67a66e114) output index `0`.
We should put the `out_point` in `cell_deps`, looks like below:
``` javascript
{
  "out_point": {
    "tx_hash": "0x8b0882715170f078f47ff08b60eff92435a0188ee53a03e5cd52b4d67a66e114",
    "index": "0x0"
  },
  "dep_type": "code"
}
```
And your type script may use this VM like below:
``` javascript
{
  "code_hash": "0xc3815b09286d825574f672bf4e04566ae6daaf1b45f3f1bcfd20c720198652ec",
  "hash_type": "data",
  "args": "0x<your ruby code in hex>",
}
```

Below is the steps to deploy by yourself.

Step 1, build the mruby binary:
```
$ git clone --recursive https://github.com/nervosnetwork/ckb-mruby
$ cd ckb-mruby
$ sudo docker run --rm -it -v `pwd`:/code nervos/ckb-riscv-gnu-toolchain:bionic-20191012 bash
root@982d1e906b76:/# apt-get update
root@982d1e906b76:/# apt-get install -y ruby
root@982d1e906b76:/# cd /code
root@982d1e906b76:/code# make
root@982d1e906b76:/code# exit
```

Step 2, deploy the binary via create a cell with the binary data:
```
$ ckb-cli wallet transfer --from-account <from-account> --to-address <to-address> --capacity 462000 --to-data-path build/entry --tx-fee 0.01
0x8b0882715170f078f47ff08b60eff92435a0188ee53a03e5cd52b4d67a66e114
```

Step 3, query the data hash of the binary:
```
$ ckb-cli rpc get_live_cell --tx-hash 0x8b0882715170f078f47ff08b60eff92435a0188ee53a03e5cd52b4d67a66e114 --index 0 --with-data
```