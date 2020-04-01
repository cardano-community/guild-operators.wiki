This is a how-to guide for getting up and running on the private Haskell testnet network (note that the codebase currently is more aligned with Byron on pBFT than shelley, and this network is primarily to simply work with familiarisation using modular components). The initial draft below is all [ilap]'s work, KUDOS to him !! 

## Install & Config Shelley's Haskell Private Testnet (currently on Real-PBFT)

### Install prerequisites

``` bash
$ curl -sSL https://get.haskellstack.org/ | sh
...

$ sudo apt install pkg-config libsystemd-dev libtinfo-dev
...
The following NEW packages will be installed:
  slack

$ git clone https://github.com/input-output-hk/cardano-node.git
Cloning into 'cardano-node'...
...
```

## Build & Install `cardano-node` and `cardano-cli`

``` bash
$ cd cardano-node/cardano-node && stack build && stack install && . ~/.profile
```
### Update

``` bash
cd ~/cardano-node && git pull -r && stack build && stack install
Copying from ...

Copied executables to /home/ilap/.local/bin:
- cardano-cli
- cardano-node
- cardano-tx-generator
- chairman
```

### Config PTN

``` bash
$ mkdir -p ~/ptn/{config,data,db}
```

#### Download `node.config` and `genesis.json` template files

``` bash
$ cd ~/ptn/config && 
curl -o pbft_config.json https://raw.githubusercontent.com/cardano-community/guild-operators/master/files/cnode_config.yaml.sample &&
curl  https://raw.githubusercontent.com/cardano-community/guild-operators/master/files/genesis.json | jq '.' > ~/ptn/pbft_genesis.json
...
## It generates random NodeID:
## We do not need NodeID, and I think NumberOfCoreNodes too.
## -e "s#NodeId:.*#NodeId:`od -A n -t u8 -N 8 /dev/urandom`#" \

$ sed -i -e "s#GenesisFile:.*#GenesisFile: `pwd`/pbft_genesis.json#" ~/ptn/config/pbft_config.json
```

### Create singing and verifying keys

For BFT members, __SKIP THIS STEP__, use the given one by `Priyank`.

``` bash
$ cardano-cli keygen --real-pbft --secret ~/ptn/data/pbft0.key --no-password
```

### Create verification key

``` bash

# Create the verification key
$ cardano-cli to-verification --real-pbft --secret ~/ptn/data/pbft0.key --to ~/ptn/data/pbft0.vfk

# Check the verification/public key
$ cardano-cli signing-key-public --real-pbft --secret ~/ptn/data/pbft0.key | awk '/base64/ { print $4}'
HyZ+SQ3odbYPHp8OyIk/nbkzbWbOXbVYmcS4mIWKoUZGiZi6b1Fb9334nvL0sgOktB7dlKnSvUcsWOQpAFFzTA==
$ cat ~/ptn/data/pbft0.vfk
HyZ+SQ3odbYPHp8OyIk/nbkzbWbOXbVYmcS4mIWKoUZGiZi6b1Fb9334nvL0sgOktB7dlKnSvUcsWOQpAFFzTA==

```

### Create certificates
For BFT members, __SKIP THIS STEP__!
```
# Create the cert
# It's not necessary as the certs are in the genesis file.
# DO NOT CREATE CERT, DERIVE FROM GENESIS.
$ cardano-cli issue-delegation-certificate \
--config ~/ptn/config/pbft_config.json \
--since-epoch <?> \
--secret <THE ISSUER SECRET/KEY FOR GENESIS> \
--delegate-key ~/ptn/data/pbft0.key \
--certificate ~/ptn/data/pbft0.cert
```
### For BFT members only, extract your cert from genesis using below
```
# Extract cert from genesis.
grep `cat ~/ptn/data/pbft0.vfk` -B 3 -A 2 ~/ptn/config/pbft_genesis.json | sed -e 's@^.*{@{@' -e 's@^.*},@}@' > ~/ptn/data/pbft0.cert
```

## Run (Private) PTN

Get the latest topology file from [Guild's Wiki](https://github.com/cardano-community/guild-operators/wiki/Topology-for-Network-used-by-cardano-node-on-PTN) and save it as ~/ptn/config/pbft_topology.json

### For Active node

``` bash
# Run the node
# v1.9.1 does not use it anymore --genesis-hash `cardano-cli print-genesis-hash --genesis-json pbft_genesis.json` \
# v1.9.1 does not use it anymore--genesis-file ~/ptn/config/pbft_genesis.json \
$ cardano-node run \
          --config ~/ptn/config/pbft_config.json \
          --database-path ~/ptn/db \
          --host-addr `curl ifconfig.me` \
          --signing-key ~/ptn/data/pbft0.key \
          --delegation-certificate ~/ptn/data/pbft0.cert \
          --port 9000 \
          --socket-path ~/ptn/data/pbft_node.socket \
          --topology ~/ptn/config/pbft_topology.json
```


### For Passive node

``` bash
$ cardano-node run \
  --config ~/ptn/config/pbft_config.json \
  --database-path ~/ptn/db \
  --host-addr `curl ifconfig.me` \
  --port 9000 \
  --topology ~/ptn/config/pbft_topology.json
```

## Create addresses from key.

``` bash
$ cd ~/ptn/config &&
cardano-cli signing-key-address --real-pbft --testnet-magic `jq '.protocolConsts.protocolMagic' ~/ptn/config/pbft_genesis.json` --secret ~/ptn/data/pbft0.key
2cWKMJemoBamE3NqsmfLZjLZ87jPzYLtByRQuvSngWjqKCJE3zh3T9Be43EU1PGQqon88
VerKey address with root f57cfc08dd0db9f2806a35a2fb3770a7cfaa08972f074c96b7c48fbf, attributes: AddrAttributes { derivation path: {} }
```

[ilap]: https://github.com/ilap