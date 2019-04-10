This document keeps all known type/version/binary_ref combinations with the algorithms each one use



|   type     | version  |    binary_ref    |    args                         |    algorithm                  |
|------------|----------|------------------|---------------------------------|-------------------------------|
|    0x00    |   0x00   |    0x00000002    |   PKHash by blake2b(32 bytes)   | secp256k1_blake2b_sighash_all |
|    0x01    |   0x00   |    0x00000003    |   PKHash by blake160(20 bytes)  | secp256k1_blake2b_sighash_all |

* `blake160` means taking the first 160 bits of blake2b hash results