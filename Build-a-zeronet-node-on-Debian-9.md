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

Install OPAM utility needed to build the OCaml code.
```
wget https://raw.github.com/ocaml/opam/master/shell/opam_installer.sh -O - | sh -s /usr/local/bin
opam switch "tezos" --alias-of 4.06.1
eval `opam config env`
```
Get the zeronet source code.
```
git clone -b zeronet https://gitlab.com/tezos/tezos.git
cd tezos
```

Install packages manually (Instead of using `make build-deps`, which is not currently working. Thanks to @anarcode for the workaround.)
```
opam install astring base biniou cmdliner cohttp cohttp-lwt cohttp-lwt-unix conduit conduit-lwt conduit-lwt-unix cppo_ocamlbuild cpuid cstruct cstruct-lwt ezjsonm fieldslib fmt hex ipaddr irmin js_of_ocaml js_of_ocaml-compiler jsonm logs lwt mtime nocrypto ocaml-migrate-parsetree ocb-stubblr ocp-ocamlres ocplib-endian ocplib-json-typed ppx_ast ppx_core ppx_deriving ppx_driver ppx_fields_conv ppx_metaquot ppx_optcomp ppx_sexp_conv ppx_tools_versioned ppx_type_conv stdio topkg uri uutf yojson base64 cppo easy-format magic-mime ocaml-compiler-libs ppx_derivers ppx_traverse_builtins re result sexplib stringext
```

Compile it.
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


