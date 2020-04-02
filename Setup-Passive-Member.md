### Config for pHTN - as a Passive node

#### Create singing and verifying keys

``` bash
$ cardano-cli keygen --real-pbft --secret ~/ptn/data/pbft0.key --no-password
```

#### Create verification key

``` bash

# Create the verification key
cardano-cli to-verification --real-pbft --secret ~/ptn/data/pbft0.key --to ~/ptn/data/pbft0.vfk

# Check the verification/public key
cardano-cli signing-key-public --real-pbft --secret ~/ptn/data/pbft0.key | awk '/base64/ { print $4}'
# HyZ+SQ3odbYPH...A==
cat ~/ptn/data/pbft0.vfk
# HyZ+SQ3odbYPH...A==

```

#### Create certificates
```
$ cardano-cli issue-delegation-certificate \
--config ~/ptn/config/pbft_config.json \
--since-epoch <?> \
--secret <THE ISSUER SECRET/KEY FOR GENESIS> \
--delegate-key ~/ptn/data/pbft0.key \
--certificate ~/ptn/data/pbft0.json
```
#### Start Passive Node

``` bash
CNODE_HOME=/opt/cardano/cnode
cardano-node run \
          --config $CNODE_HOME/files/ptn0.yaml \
          --database-path $CNODE_HOME/db \
          --host-addr $(curl ifconfig.me) \
          --signing-key $CNODE_HOME/priv/pbft0.key \
          --delegation-certificate $CNODE_HOME/files/pbft0.json \
          --port 9000 \
          --socket-path $CNODE_HOME/sockets/0 \
          --topology $CNODE_HOME/files/topology.json
```