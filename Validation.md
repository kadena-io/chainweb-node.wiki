# Overview

There are different kinds of properties for Chainweb. The following is one
possible classification of requirements for Chainweb.

*   *Chainweb Consistency*

    No invalid blocks are included in the chain and no unintended hard forks
    happen.

    All data that is authenticated is available, i.e. the hash can be checked.

    All authenticated data satisfies all correctness constraints.

    If this property is violated, the integrity of assets that are represented
    by the chain might be compromised (e.g. double spends, stolen funds, etc.).
    In worst case the chainweb version would have to be abandoned and new
    genesis headers for a new Chainweb version would have to be generated.

*   *Consensus Availability*

    Nodes can perform validation of blocks.

    Consensus exist across the network, but the block rate may be persistently below the
    acceptable target range or it might be even zero.

    There are not forks of large sections of the network beyond the confirmation
    depth.

    Bootstrap nodes are up and available for synchronization of cuts and chain
    data. Possibly in read-only mode.

*   *Mining Availability*

    Mining of possibly empty blocks happens at target rate and consensus is
    established.

*   *Transaction Processing Availability*

    Transactions (with sufficient gas) are processed and include in blocks up to
    the tx limit of blocks.

The reminder of this document is concerned only with *Chainweb Consistency*.

# Block Validation

We distinguish between intrinsic and inductive properties. Intrinsic properties
are properties of just a single block header and don't depend on the chain
context. Inductive properties relate the block header to it's context in a chain
and are established inductively with respect to the parent header.

Most (pure) properties of block headers are implemented in the module
[Chainweb.BlockHeader.Validation](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs).
The module is well documented, and the code of most properties is short and easy
to understand.

## Chain Properties

Intrinsic block header properties:

1.  [`prop_block_hash`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs):
    The block hash of the block header is the result of computing the hash for
    the block.

2.  [`prop_block_pow`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs):
    The POW hash of the block header is smaller than the target.

3.  [`prop_block_genesis_parent`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs):
    A block header is the genesis block header of the chain and the Chainweb
    version of the block header if and only if the parent hash is the genesis
    parent hash of the respective chain and Chainweb version.

4.  [`prop_block_genesis_target`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs):
    If a block header is the genesis block header of the chain and the Chainweb
    version of the block header then the block target is the genesis block
    target of the respective chain and Chainweb version.

5.  [`prop_block_current`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs): The creation time of the block header is smaller or
    equal the current time.

Inductive block header properties:

6.  [`prop_block_height`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs):
    The height of the genesis block header is 0 and the block height of the
    parent header plus one, otherwise.

7.  [`prop_block_chainwebVersion`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs):
    The chainweb version of the header equals the version of the parent header.

8.  [`prop_block_creationTime`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs):
    The creation time of the block header is strictly larger than the creation
    time of the parent header.

9.  [`prop_block_weight`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs):
    The weight of the block header is difficulty of the POW target of the header
    plus the weight of the parent header.

10. [`prop_block_chainId`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs):
    The chain id of the block header equals the chain id of the parent header.

11. [`prop_block_target`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs):
    The given target of the block is not correct. The target of the first block
    of an epoch is the adjusted target of the previous epoch. For all other
    blocks the target equals the target of the parent block.

12. [`prop_block_epoch`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/BlockHeader/Validation.hs):
    The epoch start time value of the block is incorrect. The epoch start time
    of the first block of an epoch equals the block creation time of that block.
    For all other blocks the epoch start time equls the epoch start time of the
    parent block.

13. [`prop_payload_hash`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/Sync/WebBlockHeaderStore.hs#L299):
    The payload hash matches the payload hash computed from the
    `PayloadWithOutputs` data structure that results from calling pact
    validation with the `PayloadData` of the block for the parent hash of the
    block.

    The match of the payload hashes is checked in
    [PactExecutionService](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/Pact/PactService.hs#L310)

## Chainweb Properties:

Intrinsic:

14. [`prop_block_adjacent_chains`](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/Sync/WebBlockHeaderStore.hs#L279):
    There is an adjacent parent entry for each adjacent chain of the chain of
    the block header for the Chainweb version of the block header.

    This is also checked each time a block header is decoded.

Inductive:

15.  `prop_block_adjacent_chainId`:
    The chain id of an adjacent block header is the same as the chain id of the
    block header.

16.  `prop_block_adjacent_chainwebVersion`:
    The chainweb version of an adjacent block header is the same as the chainweb
    version of the block header.

Existence of adjacent parent hashes is guaranteed by the
[dependency resolution
code](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/Sync/WebBlockHeaderStore.hs#L279)

Braiding is implied by cut validation, which provides a stronger guarantee. In
particular each block that is part of a cut satisfies the braiding invariant.

## Enforced Implicitely

Not explicitly checked but covered by other validation properties:

*   `prop_block_adjacent_chains` (covered by adjacent parent validation)
*   `prop_block_adjacent_chainId` (covered by adjacent parent validation + chain properties)
*   `prop_block_adjacent_chainwebVersion` (covered by adjacent parent validation + chain properties)

## Optional

17.  `prop_block_adjacent_creationTime`:
    creation time of an adjacent block header is strictly smaller than the creation time of
    the block header.

There is a [TODO](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/Sync/WebBlockHeaderStore.hs#L289)
for adding the additional (but currently not strictly needed) guarantee that all
block headers in the block header database have a valid braiding.

# Cut Validation

This is enforced by the cut merging code, in particular in the function
`joinIntoHeavier`, which calls
[tryMonotonicCutExtension](https://github.com/kadena-io/chainweb-node/blob/master/src/Chainweb/Cut.hs#L333)

In particular it is guaranteed that

1.  block headers are from the ChainGraph of the Cut,
2.  the result of joining two cuts is a cut, and
3.  the result of joining to cuts has valid braiding.

# Payload Validation

The following list is incomplete.

1.  Each transaction hash is unique
    (Question: the pact documentation states that each transaction nonce is
    unique which is a strictly stronger property. Is this needed?)

2.  Outputs correspond to the pact semantics for the respective pact version on
    on the chain for the given block. I.e. the db state at the beginning of the
    transaction is the db state at the end of the previous transaction.

3.  Chain id is matches the chain id of the block

4.  Chainweb version matches the version of the block

# Implementation

For each block header in the block header db it is guaranteed that

1.  the block satisfies all block validation properties,
2.  the parent header exists in the block header db,
3.  all adjacent parent headers exist the block header dbs of their respective
    chains, and
4.  the payload for the payload hash exists in the payload db.

For each cut in the cut db it is guaranteed that

5.  each block header in the cut exists in the block header db and
6.  the blocks in the cut satisfy the Chainweb braiding properties.

TODO: describe guarantees of the pact database.

# Mempool

The behavior of the Mempool should not be relevant for *Chainweb Consistency* as
defined above. Block validation and Pact validation in particular should not
make any assumptions about the soundness of transactions in the Mempool. Any
transaction in the Mempool must be fully validated when it is inserted into a
block in the context of that block.

For performance reasons, and in order to provide *Transaction Processing
Availability* the Mempool should perform *wellformedness* checks on transactions
and avoid spending resources on not well formed transactions by failing fast and
early. But this isn't a requirement for *Chainweb Consistency*.
