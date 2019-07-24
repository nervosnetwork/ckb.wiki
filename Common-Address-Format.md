This document keeps all known type/code_hash_ref combinations with the algorithms each one use

Payload fields in CKB Address

|   type     |    parameter1    | parameter2  | lock script |
|------------|------------------|-------------|-------------|
|    0x01    | 1 byte code hash index |  PK/PKHash  | {code_hash: libs[p1], args:[p2]} |
|    other   | reserved  |  --   | -- |

Algorithms identified by code hash index

|     code hash index  | code_hash    | args |
|----------------|---------------------|------|
|      0x00      | SECP256K1 + blake160 | blake160(PK)  |
|      reserved      | -- | --  |

* `blake160` means taking the first 160 bits of blake2b hash results