Login to new Debian 9 system and update its base packages.
```
ssh root@192.155.xxx.xxx
apt-get update
apt-get upgrade -y
```

Create a user account for building and running tezos.
```
adduser tezos
adduser tezos sudo
su - tezos
```

Install debian packages needed to start building tezos binaries.  The actual build scripts will install more packages.
```
sudo apt-get install -y patch unzip make gcc m4 git g++ aspcud
```

Install OPAM utility needed to build the OCaml code. (The 2.0.0~rc version of opam seems to work better than the stable default of 1.2.2, so we install that.)

```
wget https://github.com/ocaml/opam/releases/download/2.0.0-rc/opam-2.0.0-rc-x86_64-linux
sudo mv opam-2.0.0-rc-x86_64-linux /usr/local/bin/opam
sudo chmod a+x /usr/local/bin/opam
```

Now set up the opam switch needed to build tezos. (This assumes a fresh start. Move/remove the ~/.opam directory if it exists already.)
```
opam init --bare
opam switch create 4.06.1
eval $(opam env)
```

Get the zeronet source code.
```
git clone -b zeronet https://gitlab.com/tezos/tezos.git
cd tezos
```

Install OCaml dependencies (and some system package dependencies too). If prompted about installing the `depext` package, agree.
```
make build-deps
```

Pin jbuilder so that any `opam upgrade` does not touch it. I'm not *sure* that this is essential. It seemed to help
```
opam pin add jbuilder 1.0+beta19
```

Compile the binaries.
```
make
```

Configure the node identity.
```
./tezos-node identity generate 24.
```

Run the node. (I also like to run the node inside a `screen(1)` session (without `nohup` or `&`) so that the process persists in the foreground and I can detach and come back to it later in another ssh session.)
```
nohup ./tezos-node run --rpc-addr :8732 --connections 10 &
```


