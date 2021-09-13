# Database Validation

When creating a new node, it is recommended to start with an existing snapshot of the database.

There are two types of databases:

1. The chain database (stored in the `$DBPATH/0/rocksDb`)
2. The pact databases (one for each chain, stored in `$DBPATH/0/sqlite`)

If the origin of snapshot is not fully trusted, the snapshot should be validated. Validation consists of two parts:

1. Validate the the Merkle tree of the chain database,
2. Rebuild the pact databases from scratch.

This can be done as follows with the following steps:

1. delete all sqlite db files from database directory before starting the node,
2. run the node with `--prune-chain-database=headers-checked`.

On startup the node will first validate all Merkel Hashes (this takes about between 45min and 3h, depending on hardware), and then rebuild the pact databases (takes about between 1h and 4h, depending on hardware). After that the db is fully validated and the `--prune-chain-database` flag can be omitted when restarting the node.

It is also recommended to configure the node so that it doesn't connect to the network during db validation. (use `--enable-private`, `--enable-ignore-bootstrap-nodes`, `--disable-mempool-p2p`.)

To speed up the process, ideally, one should use a machine with SSD disks and more than 20 fast CPU cores, or at least as close to 20 cores as possible. (It can be done a bit faster by putting the dbs on a RAM-disk of about 64GB, but than one has to make sure to persist the resulting databases before rebooting the machine).

# Step by Step Instructions

Configure the location of your database (must match whatever is specified in the chainweb node configuration file or provide via `--database-directory`).

```sh
DBDIR=${DBDIR:-$HOME/.local/share/chainweb/}
```

## Obtain a Database Snapshot

The following command synchronizes a snapshot of the chain database. It does not download the pact databases, because those are deleted anyways for validation steps.

Pick a chainweb node that is geographically close to you for `SERVER` (note that only some bootstrap nodes provide `rsync` access to the db`, if possible use a different source).

```sh
SERVER=${SERVER:-us-e3.chainweb.com}
rsync -avz --delete "${SERVER}::db/0/rocksDb" "$DBDIR/0/rocksDb"
rsync -avz --delete "${SERVER}::db/0/rocksDb" "$DBDIR/0/rocksDb"
rsync -avz --delete "${SERVER}::db/0/rocksDb" "$DBDIR/0/rocksDb"
rsync -avz --delete "${SERVER}::db/0/rocksDb" "$DBDIR/0/rocksDb"
```

Repeat the synchronization `rsync` commands quickly without and delay. The reason is that this synchronizes a live db and with each reacted run the amount of data that needs to be transferred is reduced and the chance of an inconsistent view decreases. If validation fails because of a corrupted rocksDb, just repeat the previous commands and try again.
 
# Validate a Database Snapshot

Delete Pact database:

```
rm -rf "$DBDIR"/0/sqlite
```

Create configuration file for Pact database replay. With this configuration
the chainweb-node will not connect to the network.

```sh
cat > validate-mainnet-db.yaml <<EOF
databaseDirectory: "$DBDIR"
chainweb:
  # this confirms the Merkle hash of the resulting payload with the respective
  # hash that is stored in the chain database.
  validateHashesOnReplay: true
  p2p:
    peer:
      interface: localhost
      hostaddress:
        port: 4445
    private: true
    ignoreBootstrapNodes: true
  transactionIndex:
    enabled: false
  mempoolP2p:
    enabled: false
  cuts:
    # The following causes full Merkle Tree validation on startup.
    # To only rebuild the Pact db set this to 'none'
    pruneChainDatabase: headers-checked
logging:
  telemetryBackend:
    enabled: false
    configuration:
      color: 'true'
  backend:
    color: 'true'
  filter:
    rules:
    - value: mempool
      key: component
      level: warn
    - value: connection-manager
      key: component
      level: warn
    - value: sync
      key: sub-component
      level: warn
    - value: MempoolAccess
      key: sub-component
      level: warn
    - value: PactService
      key: logger
      level: warn
    - value: Checkpointer
      key: logger
      level: warn
    default: info
EOF
```

Validate Chainweb database Merkle tree and rebuild Pact database:

```sh
chainweb-node --config-file=validate-mainnet-db.yaml
```

Terminate the chainweb-node when it prints the following log message: `finished synchronizing Pact DBs`

# Further Details

The Chainweb database consists of two parts:

1. The chain database, which is stored in a rocksdb database and which contains
   
   * block headers
   * raw block payloads
   * cached block outputs

   All this data is organized in a Merkle DAG which has the headers in the current cut as roots.

2. The Pact database, which is stored in a sqlite database and which contains the Pact state.

There two aspects of validating the consistency of a Chainweb database:

1. Pact history consistency
2. Consistency of the Chain Merkle Tree.

## Pact History Replay

On startup, chainweb-node synchronizes the Pact state for each chain to the state of the chain database. For this the system identifies the block which corresponds with the latest Pact state. It then rewinds the Pact state to the largest common ancestor of this block and the most recent block in the chain database of the respective chain. After that is replays that transactions of all blocks up to the most recent block on the respective chain.

An empty or non-existent Pact database corresponds to the genesis header. Therefore, if the Pact database is missing, chainweb-node rebuilds the Pact database from scratch by replaying the transactions of all blocks up to the most recent block.

It is thus possible to rebuild the Pact database of an untrusted database simply by deleting the sqlite directory from the chainweb database directory before starting chainweb-node.

Time: ~2.5 hours on a 2019 Macbook Pro at block height 1,450,000.

## Merkle Tree Validation

Chainweb-node allows to validate the chain Merkle tree while pruning the chainweb database. This can be enabled with the following
command line option:

`--prune-chain-database=headers-checked=headers-checked`

Depending on the system performance validation of the Merkle tree can take anywhere from 30 min to several hours.

Using `--prune-chain-database=headers-checked=none` completely disables database pruning and Merkle tree validation.

Time: ~35 minutes on a 2019 Macbook Pro at block height 1,450,000.