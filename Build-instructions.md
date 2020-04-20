This document is built using [IOHK build instructions](https://github.com/input-output-hk/cardano-node/blob/master/doc/building-running.md) as base with additional info, which we can propose to add if it makes sense.

#### Using Cabal

The code in the Haskell node also requires that the development packages for a couple of Linux
system libraries be installed:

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

#### Using Nix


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