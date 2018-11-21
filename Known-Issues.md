## Serialization

- Network messages are serialized using Flatbuffers. We have not added any Flatbuffers verifier yet, so the node will crash when it receives malicious packages.

- We compute Block hash and txid by serializing with `bincode` first, which is a temporary solution. We are drafting the spec about how to calculate these hashes.

## UTXO Index

- UTXO now is indexed using Merkle AVL tree. We are going to migrate to MMR.

## Network

- The network layer uses a version of rust-libp2p. We have already found several critical issues in this version:

    - The tasks scheduling is unfair.
    - KAD creates too many tasks. Coupling with the unfair schedule, the connection is unstable, nodes can barely synchronize with each other.

- We have disabled KAD discovery. All the peers must be listed in the configuration file as boot nodes manually to set up a network.

- We will upgrade to the latest version of `rust-libp2p`, and may fork it to meet our milestones.


## PoW Engine

- PoW Engine is configurable. We are still experimenting with different solutions.