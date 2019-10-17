The following examples make use of the following environment variables.

* `NODE`: Hostaddress (IP or domain name) of a chainweb node.
* `CHAINWEB_VERSION`: chainweb version to use (e.g. `development` or `testnet02`
* `CHAIN_ID`: chain id to use (e.g. 0,1,2...)
* `BLOCKHEADER_HASH`: block hash of the header the is queried
* `PAYLOAD_HASH`: hash of the payload that is queried

Example setup for devnet:

```sh
export NODE=us1.tn1.chainweb.com
export CHAINWEB_VERSION=development
export CHAIN_ID=0
```

# Current Cut

```sh
curl -sk "https://${NODE}/chainweb/0.0/${CHAINWEB_VERSION}/cut" | python -m json.tool
```

# Block Headers

### Binary encoded:

```sh
curl -sk "https://${NODE}/chainweb/0.0/${CHAINWEB_VERSION}/chain/${CHAIN_ID}/header/${BLOCKHEADER_HASH}" -H 'accept:application/octet-stream' | xxd -p
```

### Binary/Base64 encoded:

```sh
curl -sk "https://${NODE}/chainweb/0.0/${CHAINWEB_VERSION}/chain/${CHAIN_ID}/header/${BLOCKHEADER_HASH}"
```

### JSON encoded:

```sh
curl -sk "https://${NODE}/chainweb/0.0/${CHAINWEB_VERSION}/chain/${CHAIN_ID}/header/${BLOCKHEADER_HASH}" -H 'accept:application/json;blockheader-encoding=object' | python -m json.tool
```

# Payloads

### Without outputs

```sh
curl -sk "https://${NODE}/chainweb/0.0/${CHAINWEB_VERSION}/chain/${CHAIN_ID}/payload/${PAYLOAD_HASH}" | python -m json.tool
```

### With outputs

```sh
curl -sk "https://${NODE}/chainweb/0.0/${CHAINWEB_VERSION}/chain/${CHAIN_ID}/payload/${PAYLOAD_HASH}/outputs" | python -m json.tool
```

# Peers

### Cut endpoint

```sh
curl -sk "https://$NODE/chainweb/0.0/${CHAINWEB_VERSION}/cut/peer" | python -m json.tool
```
