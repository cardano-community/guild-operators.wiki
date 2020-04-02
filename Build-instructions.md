This document is built using [IOHK build instructions](https://github.com/input-output-hk/cardano-node/blob/master/doc/building-running.md) as base with additional info.

### Building Under Debian and Ubuntu

#### Using Cabal

The instructions for Debian and Ubuntu are largely identical.

The required versions are [GHC 8.6.5][ghc865] and [Cabal-3.0][cabal30].
You best get them with the Haskell installer tool [ghcup][ghcup].

```
curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh
```
confirm 2x ENTER and type YES at the end to add ghcup to your PATH variable
Then restart your terminal session or execute 

```
source /home/mgu/.ghcup/env
``` 
to use the ghcup command for the next steps

Now install and activate the required GHC version
```
ghcup install 8.6.5
ghcup set 8.6.5
ghc --version
```
The code in the Haskell node also requires that the development packages for a couple of Linux
system libraries be installed:
```
sudo apt-get update
sudo apt-get -y install libgmp-dev libssl-dev libtinfo-dev libsystemd-dev zlib1g-dev
```

If you're using CentOS, the corresponding packages will be:
```
sudo yum update
sudo yum -y install gmp-devel openssl-devel ncurses-libs systemd-devel zlib-devel
```
Finally the Cardano Node git repo can be cloned and the code built:
```
git clone https://github.com/input-output-hk/cardano-node
cd cardano-node
cabal build all
```

Now you can copy the binaries into your ~/.local/bin folder (when part of the PATH variable)
```
cardano-node
cardano-cli
chairman
```

You can see the build location path from the last few output lines of `cabal build all` command.
For example, for cardano-cli 1.9.3 it is 
```
~/cardano-node/dist-newstyle/build/x86_64-linux/ghc-8.6.5/cardano-node-1.9.3/x/cardano-cli/build/cardano-cli/
```

