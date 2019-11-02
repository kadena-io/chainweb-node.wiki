### How do I set up a CPU miner on AWS?

1. Launch an instance running NixOS (search for "nixos" under "Community AMIs")
2. After your instance starts, log in using

```
ssh -i <your-ssh-key> root@<instance-public-ip>
```

3. Install nix with the following command:

```
$ nix-env --option substituters http://nixcache.kadena.io --option trusted-public-keys kadena-cache.local-1:8wj8JW8V9tmc5bgNNyPM18DYNA1ws3X/MChXh1AQy/Q= -i /nix/store/nx9xmzm0xvaxfwlrwr8k7g4693y9wfw2-chainweb-1.0.1
```

4. Install some useful utilities

```
$ nix-env -iA nixos.tmux nixos.htop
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
### How can I check my balance? 
### How can I check my account details? 
### How can I tell if a node is minable
### Help, I'm getting 404 errors!
### Help, I'm getting Peer Sync errors!
### How can I tell my miner is mining? 
### I keep seeing "work preempted" - what does this mean? 
### Help, I deleted my config! How can I regenerate it?
### How come my balance doesn't exist on all chains?
### How can I report errors in the documentation?
### Where can I find more information about Kadena tokens?

