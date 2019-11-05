### Where can I find more information about Kadena tokens?

Check out our [Medium](https://medium.com/kadena-io) account and our [Coinlist](https://coinlist.co/kadena) page for more information and updates. 

### What Hashing algorithm do you use for POW work? 

`Blake2s_256`

### Where can I find the binaries? 

You can find the binaries [here](https://github.com/kadena-io/chainweb-node/releases). Please make sure you are on the most up to date release, or it's possible that your miner/node will not work!

### Where can I see network hashrate and explore blocks? 

Our [block explorer](https://explorer.chainweb.com/mainnet) contains all of this information and more. 

### What kind of computer is required to run a Chainweb node?

We recommend 4 GB of RAM.  It may be possible to make it work with 2 GB of RAM, but you may also run into trouble with that.

Currently disk space is rarely an issue.  A few gigs should be more than enough.  However, the amount of data in the blockchain will continually grow, and eventually will consume a significant amount of disk space.  Plan accordingly.

### How do I set up a CPU miner on AWS?

1. Launch an instance running NixOS (search for "nixos-19.03.173335" under "Community AMIs")
2. After your instance starts, log in using (without angle brackets)

```
ssh -i <your-ssh-key> root@<instance-public-ip>
```

3. Install nix with the following command:

```
$ nix-env --option substituters http://nixcache.kadena.io --option trusted-public-keys kadena-cache.local-1:8wj8JW8V9tmc5bgNNyPM18DYNA1ws3X/MChXh1AQy/Q= -i /nix/store/8k2smzb4wvycyp1cysw0pzmh8i71644b-chainweb-1.0.2
```

(if you already have Kadena's nix cache in your `/etc/nix/nix.conf`, you can install with the simpler)

```
$ nix-env -i /nix/store/8k2smzb4wvycyp1cysw0pzmh8i71644b-chainweb-1.0.2
```

4. Install some useful utilities

```
$ nix-env -i tmux htop
```

5. Run tmux

```
$ tmux
``` 

6. Start your miner inside tmux

```
$ chainweb-miner cpu --cores 4 --node <node-hostname>:443 --miner-key <your-public-key> --miner-account <your-public-key>
```

### What is the target block time?

30 seconds

### What are the available bootstrap  nodes

All bootstrap nodes are running on port 443.

- us-e1.chainweb.com
- us-e2.chainweb.com
- us-e3.chainweb.com
- us-w1.chainweb.com
- us-w2.chainweb.com
- us-w3.chainweb.com
- jp1.chainweb.com
- jp2.chainweb.com
- jp3.chainweb.com
- fr1.chainweb.com
- fr2.chainweb.com
- fr3.chainweb.com

### What are the available mining nodes? 

All bootstrap nodes are running on port 443.

- us-e3.chainweb.com
- us-w3.chainweb.com
- jp3.chainweb.com
- fr3.chainweb.com

### How can I check my balance? 

You can check your account balance by sending a Pact local API request calling `coin.get-balance` on any node. 

For more on how to do this, see: [Pact Local Queries](https://github.com/kadena-io/chainweb-node/wiki/Pact-Local-Queries)

### How can I check my account details? 

You can check your account details by sending a Pact local API request calling `coin.details` on any node. 

For more on how to do this, see: [Pact Local Queries](https://github.com/kadena-io/chainweb-node/wiki/Pact-Local-Queries)

### How can I tell if a node is minable

Keep up to date with the list of minable nodes, or to test or yourself, point your miner at any of the available nodes and see if it starts mining. This is easiest if you set the default log level to `debug`. For example: 

```bash
./chainweb-miner cpu --cores 2 --node us-w2.chainweb.com:443 --miner-account <some account> --miner-key <some key>  --log-level debug
```

### Help, I'm getting 404 errors!

Miners will receive 404 errors when miners fail to connect to a node. This can happen for a variety of reasons: 

#### Network misconfiguration 

If you do not have incoming and outgoing SSL traffic enabled on your router, miners will 404. Please make sure that you have the correct router configuration. NATs tend to be a problem if you are running on AWS. Make sure this is _off_.

#### The node is down

If you receive a 404, the node may be down. Diagnose this by either pinging a node with `ping -c 3 <node ip>` and seeing if it pings back or sending a cURL request to a node's health check endpoint: 

```bash
curl -k https://<node-ip>:443/health-check 
```

A healthy node should return the following: 

```bash
Health check OK.
```

If a node is down, simply switch your miner to a new node which is up. In general, bootstrap nodes should always be up for mining, but it is usually fastest to mine to a peer due to lower congestion rates. 

### Help, I'm getting Peer Sync errors!

If you're running a node and getting something like this the following, then it means that peer synchronization has failed:

```haskell
  (InternalException (HostCannotConnect "76.170.96.97" [Network.Socket.connect: <socket: 142>: does not exist (Connection refused)])))
2019-11-01T05:10:29.869Z [Warn] [chainwebVersion=mainnet01|peerId=E--IPo|port=4430|host=<some host>|component=cut|sub-component=sync|sync=payload] failed to sync peers from <some node>:7463#Asb8rw: ConnectionError (HttpExceptionRequest Request {
  host                 = "<some host>"
  port                 = 7463
  secure               = True
  requestHeaders       = [("Accept","application/json;charset=utf-8,application/json")]
  path                 = "/chainweb/0.0/mainnet01/cut/peer"
  queryString          = ""
  method               = "GET"
  proxy                = Nothing
  rawBody              = False
  redirectCount        = 10
  responseTimeout      = ResponseTimeoutMicro 10000000
  requestVersion       = HTTP/1.1
}
```

This can happen for a variety of reasons. 

#### Out of date binaries

One of the most prevalent is that a node is attempting to enter the network with out of date binaries or dependencies. For example, if a node is attempting to synchronize with an improper version of `librocksdb`, then peer synchronization will fail. The solution is to make that all are up to date with the most recent official release of `chainweb-node`. 

#### Timeout exceptions

If the synchronizing node fails to provide timely feedback, nodes will receive a timeout exception. In general this is fine, and only considered a warning. No cause for alarm, and nodes can sync to alternative nodes in the meantime. These exceptions are usually post-fixed by a `ConnectionTimeout` statement.

#### Something went wrong

"Something went wrong" exceptions are thrown when an internal server error occurs due to misconfiguration. Just in case, however, consider asking in the Discord to check with us and make sure your node is configured correctly and on a happy path. 

### Help, I deleted my config! How can I regenerate it?

Issue `./chainweb-node --print-config` to create a fresh config yaml. 

### How come my balance doesn't exist on all chains?

Chainweb's architecture is unique in the fact that account names are not global entities. Account names, as a result, only exist for whatever chain on which you create them. Consequently, you will also have a balance per chain. Chainweb supports [cross-chain transfers](https://github.com/kadena-io/chainweb-node/blob/5ba732d8d003d00afb68053bab6b2f549d6157bc/pact/coin-contract/coin.pact#L408) which allow you to unify your accounts across all chains, but there is always the possibility that if you wait, you will not be able to reserve the account name you want, so reserve quickly. 

### How do I create an account? 

Since transactions are turned off in Chainweb until December 6th, 2019, there is only one way to create an account in the coin contract: become a miner. When you win a block for the first time on some chain, an entry is made in that chain's coin contract ledger with your miner id for the account name and miner keys for the keyset guarding the account. Any subsequent blocks mined on that chain will reuse this account and simply add rewards to the existing balance on that chain. If you are not a miner, you will have to wait until transactions are turned on to reserve any names. 

### How can I discover peers to mine? 

Every chainweb node maintains a list of peers. If you want a list of peers to mine, curl the `/cut/peer` endpoint on any node to discover its list of peers. A good start would be any bootstrap node: 

```bash
→ curl -sk "https://us-e2.chainweb.com/chainweb/0.0/mainnet01/cut/peer" | python -m json.tool | grep hostname
                "hostname": "176.9.155.62",
                "hostname": "us-e3.chainweb.com",
                "hostname": "ec2-52-90-219-244.compute-1.amazonaws.com",
                "hostname": "ec2-52-90-219-244.compute-1.amazonaws.com",
                "hostname": "sg.blockventur.es",
                "hostname": "jp2.chainweb.com",
                "hostname": "46.101.138.85",
                "hostname": "138.197.1.18",
                "hostname": "139.9.250.2",
                "hostname": "fr2.chainweb.com",
                "hostname": "us-w2.chainweb.com",
                "hostname": "3.133.150.112",
                "hostname": "us-w1.chainweb.com",
                "hostname": "45.55.44.109",
                "hostname": "198.11.174.208",
                "hostname": "electrumx.xpresit.net",
                "hostname": "52.59.31.81",
                "hostname": "204.12.208.162",
                "hostname": "51.68.125.180",
                "hostname": "kadenamining.com",
                "hostname": "194.8.3.67",
                "hostname": "194.8.3.66",
                "hostname": "159.203.110.246",
                "hostname": "165.227.120.51",
                "hostname": "68.183.52.129",
                "hostname": "157.245.158.238",
                "hostname": "34.224.26.11",
                "hostname": "18.188.85.154",
                "hostname": "3.85.163.10",
                "hostname": "35.202.222.36",
                "hostname": "134.209.219.168",
                "hostname": "76.234.69.149",
                "hostname": "3.15.198.246",
                "hostname": "54.235.54.129",
                "hostname": "us-w3.chainweb.com",
                "hostname": "us-e2.chainweb.com",
                "hostname": "144.76.57.201",
                "hostname": "39.99.139.143",
                "hostname": "3.91.216.143",
                "hostname": "45.55.35.136",
                "hostname": "fr1.chainweb.com",
                "hostname": "45.55.48.112",
                "hostname": "159.203.174.78",
                "hostname": "159.203.97.208",
                "hostname": "jp3.chainweb.com",
                "hostname": "a056aa11effd211e9804d028deada979-1489191938.us-east-2.elb.amazonaws.com",
                "hostname": "188.150.103.124",
                "hostname": "68.183.154.83",
                "hostname": "142.93.184.114",
                "hostname": "us-e1.chainweb.com",
                "hostname": "118.189.191.191",
                "hostname": "34.201.31.147",
                "hostname": "fr3.chainweb.com",
                "hostname": "78.47.85.65",
                "hostname": "54.200.80.43",
                "hostname": "jp1.chainweb.com",
```
### How can I report errors in the documentation?

We welcome users to raise technical issues [Github](https://github.com/kadena-io/chainweb-node/issues), and UX-related issues on [Discord](https://discordapp.com/invite/bsUcWmX).
  