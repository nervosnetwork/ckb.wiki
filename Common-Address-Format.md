This document keeps all known type/version/binary_ref combinations with the algorithms each one use

Payload fields in CKB Address

|   type     |    parameter1    | parameter2  | lock script |
|------------|------------------|-------------|-------------|
|    0x00    | bin-hash (H256)  |  PK/PKHash  | {version:0, binary_hash: p1, args:[p2]} |
|    0x01    | bin-idx (Byte[4])|  PK/PKHash  | {version:0, binary_hash: libs[p1], args:[p2]} |

Algorithms identified by bin-idx

|     bin-idx    |  libs[bin-idex]     | args |
|----------------|---------------------|------|
|     "SP2K"     | SECP256K1 algorithm |  PK  |
|     "SP2R"     | SECP256R1 algorithm |  PK  |
|     "P2PH"     | SECP256K1 + blake160| blake160(pk)  |
|     'P2PK"     | Alias of SP2K       |  PK  |

* `blake160` means taking the first 160 bits of blake2b hash results