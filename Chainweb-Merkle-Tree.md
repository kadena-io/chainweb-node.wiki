# Block Header Merkle Tree

The following diagram shows the structure of a Block Header Merkle tree for a twenty chain graph.

Legend:

* rounded nodes: data leafs
* diamond nodes: Merkle tree roots
* round nodes: internal Merkle tree nodes
* trapezoid: sub-Merkle trees with the listed leaf nodes
* sub-graphs: nested Merkle trees

```mermaid
graph TD
  subgraph bht [BlockHeader]
    direction TB
    
    %% root
    bhash{{BlockHash}}

    %% leafs
    bf([BlockFlags])
    bc([BlockCreationTime])
    bp{{BlockParentHash}}
    bt([BlockTarget])
    %% block payloads
    bi([BlockChainId])
    bw([BlockWeight])
    bh([BlockHeight])
    bv([BlockChainwebVersion])
    be([BlockEpochStart])
    bn([BlockNonce])
    ba1{{BlockAdjacentParentHash_1}}
    ba2{{BlockAdjacentParentHash_2}}
    ba3{{BlockAdjacentParentHash_3}}

    %% inner nodes
    n0( ) --> bf & bc
    n1( ) --> bp & bt
    n2( ) --> n0 & n1
    n3( ) --> bpt & bi
    n4( ) --> bw & bh
    n5( ) --> n3 & n4
    n6( ) --> n2 & n5
    n7( ) --> bv & be
    n8( ) --> bn & ba1
    n9( ) --> n7 & n8
    n10( ) --> ba2 & ba3
    n11( ) --> n9 & n10
    bhash --> n6 & n11
    
  subgraph bpt [BlockPayload]
    direction TB
    bph{{BlockPayloadHash}}
    bph --> btt
    bph --> bot

    subgraph btt [BlockTransactions]
      direction TB
      bth{{BlockTransactionsHash}}
      bth --> txs[/MinerData, Transactions \]
    end

    subgraph bot [BlockOutputs]
      direction TB
      boh{{BlockOutputsHash}}
      boh --> outs[/Coinbase, Outputs\]
    end
  end
  end
```

There are two types of leafs in a Merkle tree:

1. Tree nodes: the value is the root of a sub-Merkle tree without additional hashing.
2. Input nodes: the value is the tagged hash of the indexed data.

Node values are computed as follows:

1. leaf node for input data `d` : `hash(0x00 <> tag(type(d)) <> bytes(d))`
2. leaf node for sub-Merkle tree root `h`: `h`
3. inner node: `hash(0x01 <> child_0 <> child_1)`

The domain specific function `tag` assigns each type a unique a 16-bit value 
in big endian encoding. For chainweb it is defined as follows:

```hs
    type MerkleTagVal ChainwebHashTag 'VoidTag = 0x0000
    type MerkleTagVal ChainwebHashTag 'MerkleRootTag = 0x0001
    type MerkleTagVal ChainwebHashTag 'ChainIdTag = 0x0002
    type MerkleTagVal ChainwebHashTag 'BlockHeightTag = 0x0003
    type MerkleTagVal ChainwebHashTag 'BlockWeightTag = 0x0004
    type MerkleTagVal ChainwebHashTag 'BlockPayloadHashTag = 0x0005
    type MerkleTagVal ChainwebHashTag 'FeatureFlagsTag = 0x0006
    type MerkleTagVal ChainwebHashTag 'BlockCreationTimeTag = 0x0007
    type MerkleTagVal ChainwebHashTag 'ChainwebVersionTag = 0x0008
    type MerkleTagVal ChainwebHashTag 'PowHashTag = 0x0009
    type MerkleTagVal ChainwebHashTag 'BlockHashTag = 0x0010
    type MerkleTagVal ChainwebHashTag 'HashTargetTag = 0x0011
    type MerkleTagVal ChainwebHashTag 'TransactionTag = 0x0013
    type MerkleTagVal ChainwebHashTag 'TransactionOutputTag = 0x0014
    type MerkleTagVal ChainwebHashTag 'BlockTransactionsHashTag = 0x0015
    type MerkleTagVal ChainwebHashTag 'BlockOutputsHashTag = 0x0016
    type MerkleTagVal ChainwebHashTag 'MinerDataTag = 0x0017
    type MerkleTagVal ChainwebHashTag 'CoinbaseOutputTag = 0x0018
    type MerkleTagVal ChainwebHashTag 'EpochStartTimeTag = 0x0019
    type MerkleTagVal ChainwebHashTag 'BlockNonceTag = 0x0020

    -- Event Proofs
    type MerkleTagVal ChainwebHashTag 'OutputEventsTag = 0x0030
    type MerkleTagVal ChainwebHashTag 'BlockEventsHashTag = 0x0031
    type MerkleTagVal ChainwebHashTag 'RequestKeyTag = 0x0032
    type MerkleTagVal ChainwebHashTag 'PactEventTag = 0x0034
```

The chainweb Merkle tree uses `SHA512_256t` (truncated SHA512) as hash function.

