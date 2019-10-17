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

# Cut

### GET current cut

```sh
curl -sk "https://${NODE}/chainweb/0.0/${CHAINWEB_VERSION}/cut" | python -m json.tool
```

### PUT current cut

```sh
curl -sk "https://${NODE}/chainweb/0.0/${CHAINWEB_VERSION}/cut" -XPUT -d ${CUT} | python -m json.tool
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

### Query all headers in ascending order

The following queries return all block headers in the block header database including block headers on forks of the chain.

*First page:*

```sh
curl -sk "https://$NODE/chainweb/0.0/${CHAINWEB_VERSION}/chain/${CHAIN_ID}/header" | python -m json.tool
```

*Next page:*

```sh
curl -sk "https://$NODE/chainweb/0.0/${CHAINWEB_VERSION}/chain/${CHAIN_ID}/header?next=${NEXT}" | python -m json.tool
```

where `NEXT` is the value of the `next` property of the previous page.

*Page starting at `NEXT` block header of size at most `LIMIT`:*

```sh
curl -sk "https://$NODE/chainweb/0.0/${CHAINWEB_VERSION}/chain/${CHAIN_ID}/header?next=${NEXT}&limit=${LIMIT}" | python -m json.tool
```

### GET Genesis Block

```sh
curl -sk "https://$NODE/chainweb/0.0/${CHAINWEB_VERSION}/chain/${CHAIN_ID}/header?limit=1" | python -m json.tool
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

# Peer Database

### GET cut endpoint

```sh
curl -sk "https://$NODE/chainweb/0.0/${CHAINWEB_VERSION}/cut/peer" | python -m json.tool
```

### PUT cut endpoint

```sh
curl -sk "https://${NODE}/chainweb/0.0/${CHAINWEB_VERSION}/cut/peer" -XPUT -H 'content-type: application/json' -d "$PEER_INFO"
```

### GET mempool endpoints

```sh
curl -sk "https://$NODE/chainweb/0.0/${CHAINWEB_VERSION}/chain/${CHAIN_ID}/mempool/peer" | python -m json.tool
```

### PUT mempool endpoints

```sh
curl -sk "https://${NODE}/chainweb/0.0/${CHAINWEB_VERSION}/chain/${CHAIN_ID}/mempool/peer" -XPUT -H 'content-type: application/json' -d "$PEER_INFO"
```

### Compute PeerInfo

Generally, it is easier to query the peer info of a peer using a GET query for a peer database. 
Otherwise the peer info can be computed as follows.

*For peers with public certificate:*

```sh
PEER_INFO="{\"address\": {\"hostname\": \"$PEER_DOMAIN\", \"port\": 443}}"
```

*For peers with self-signed Certificates:*

The peer id is the fingerprint of the certificate.

```sh
echo |
openssl s_client -showcerts -servername ${NODE} -connect ${NODE}:443 2>/dev/null |
openssl x509 -fingerprint -noout -sha256 |
sed 's/://g' |
tail -c 65 |
xxd -r -p |
base64 |
tr -d '=' |
tr '/+' '_-'
```

The peer info is created as follows:

```sh
PEER_INFO="{\"address\": {\"hostname\": \"$PEER_IP\", \"port\": 443}, \"id\": \"$PEER_ID\"}"
```
