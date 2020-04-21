This document is built using [IOHK build instructions](https://github.com/input-output-hk/cardano-node/blob/master/doc/building-running.md) as base with additional info, which we can propose to add if it makes sense.

#### Using Cabal

##### Cardano Node
The code in the Haskell node also requires that the development packages for a couple of Linux system libraries be installed:

The instructions for **Debian and Ubuntu** are identical.
``` bash
sudo apt-get update
sudo apt-get -y install curl build-essential pkg-config libffi-dev libgmp-dev libssl-dev libtinfo-dev libsystemd-dev zlib1g-dev tmux
```

If you're using **CentOS**, the corresponding packages will be:
``` bash
sudo yum update
sudo yum -y install curl pkgconfig libffi-devel gmp-devel openssl-devel ncurses-libs systemd-devel zlib-devel tmux
# You might need to create a symlink to /usr/lib64/libtinfo.so as per below if one does not already exist
# sudo ln -s $(ls -1 /usr/lib64/libtinfo.so* | tail -1) /usr/lib64/libtinfo.so
# sudo ln -s $(ls -1 /usr/lib64/libtinfo.so* | tail -1) /usr/lib64/libtinfo.so.5
```

The required versions are [GHC 8.6.5][ghc865] and [Cabal-3.0][cabal30].
You best get them with the Haskell installer tool [ghcup][ghcup].
``` bash
curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh
```
confirm 2x ENTER and type YES at the end to add ghcup to your PATH variable
Then restart your terminal session or execute 
``` bash
source ~/.ghcup/env
``` 
to use the ghcup command for the next steps

Now install and activate the required GHC version
``` bash
ghcup install 8.6.5
ghcup set 8.6.5
ghc --version
```

Finally the Cardano Node git repo can be cloned and the code built:
``` bash
git clone https://github.com/input-output-hk/cardano-node
cd cardano-node
cabal build all
```

Now you can copy the binaries into your ~/.local/bin folder (when part of the PATH variable).

```
cardano-node
cardano-cli
chairman
```

You can see the build location path from the last few output lines (starting with Linking) of `cabal build all` command.
For example, for cardano-cli 1.10.1 it is 
```
~/cardano-node/dist-newstyle/build/x86_64-linux/ghc-8.6.5/cardano-node-1.10.1/x/cardano-cli/build/cardano-cli/
```
##### Cardano DB Sync tool

Instructions below you'd want to create a local postgresql instance, with a working build. For now, we leave the set up and securing of postgres Database to the user.

Follow steps below to set up Postgres Server:
``` bash
sudo yum install -y postgresql-server postgresql-server-devel postgresql-contrib postgresql-devel
sudo postgresql-setup initdb
sudo systemctl start postgresql
sudo systemctl enable postgresql
sudo su postgres
## TODO: Add instructions for creating users and setting security
## TODO: Verify connection for normal user via psql 
```

To build the cardano-db-sync tool , the instructions are similar to cardano-node:
``` bash
git clone https://github.com/input-output-hk/cardano-db-sync
cd cardano-db-sync
cabal build all
```
Now you can copy the cardano-db-sync binary to your ~/.local/bin folder as before using the output (scan for line starting with *Linking..*).

Verify that you can connect to your postgres instance at shell level
``` bash
## TODO: echo "localhost:host:5432:cexplorer_phtn:$(whoami):$PGPASSWORD > /opt/cardano/cnode/priv/.pgpass

export PGPASSFILE=/opt/cardano/cnode/priv/files/.pgpass
psql cexplorer_phtn
## TODO: Sample successful output

```

Prepare DB:
``` bash
## Edit scripts/postgresql-setup.sh, replace value for PGPASSFILE and string cexplorer with cexplorer_phtn
scripts/postgresql-setup.sh --dropdb #if exists already, will fail if it doesnt - thats OK
scripts/postgresql-setup.sh --createdb
# Verify output is successful
```

Start cardano-db-sync tool:
``` bash
PGPASSFILE=/opt/cardano/cnode/priv/files/.pgpass cardano-db-sync --config /opt/cardano/cnode/files/ptn0.yaml --genesis-file /opt/cardano/cnode/files/genesis.json --socket-path /opt/cardano/cnode/sockets/pbft_node.socket --schema-dir schema/
```

To test, connect to postgres instance and execute commands as per below:
``` bash
export PGPASSFILE=/opt/cardano/cnode/priv/files/.pgpass
psql cexplorer_phtn
# \dt
# select * from meta;
# select * from tx;
```

#### Using Nix (depreciated)

*We are depreciating use of Nix due to maintainance efforts to keep docos up-to-date and target audience, we fear in absence of maintainers - these instructions would almost always be behind the rest of the document*

The [Nix Package Manager][nix] can be installed on most Linux distributions by downloading and
running the installation script:
``` bash
curl https://nixos.org/nix/install > install-nix.sh
./install-nix.sh
```
and following the directions.

To improve build speed, it is possible to set up a binary cache maintained by IOHK (**this is optional**):
``` bash
sudo mkdir -p /etc/nix
cat <<EOF | sudo tee /etc/nix/nix.conf
substituters = https://cache.nixos.org https://hydra.iohk.io
trusted-public-keys = iohk.cachix.org-1:DpRUyj7h7V830dp/i6Nti+NEO2/nhblbov/8MW7Rqoo= hydra.iohk.io:f/Ea+s+dFdN+3Y/G+FDgSq+a5NEWhJGzdjvKNGv0/EQ= cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY=
EOF
```

Once Nix is installed, log out and then log back in and then in a `nix-shell` session:
```
git clone https://github.com/input-output-hk/cardano-node
cd cardano-node
nix-build -A scripts.mainnet.node -o mainnet-node-local
./mainnet-node-local
```