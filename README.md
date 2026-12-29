# magnolia-signer challenge VM

This is a virtual machine that runs [magnolia-signer][] on Debian stable. There is
one for arm64 and one for amd64. The one that matches your computer is much faster.

The source is commit [`837fb310b8e5`][source] of https://github.com/geomys/magnolia.
[`build.sh`][] built the images on 2026-12-29 from the Debian 13 cloud images,
with Go 1.27.5 and the Debian packages of that day. ZFS is from Debian backports.

This is v2. See the [changelog](#changelog) for what changed since v1.

[magnolia-signer]: https://github.com/geomys/magnolia/tree/837fb310b8e5d80084ee50cfd276c36c821c612d/cmd/magnolia-signer
[source]: https://github.com/geomys/magnolia/tree/837fb310b8e5d80084ee50cfd276c36c821c612d
[`build.sh`]: https://github.com/geomys/magnolia/blob/837fb310b8e5d80084ee50cfd276c36c821c612d/internal/signer/vmtest/image/build.sh

## Run it

You need QEMU 8.0 or later, and curl with OpenSSL 3.5 or later (for ML-DSA).
On macOS, the system curl doesn't work, so run `brew install qemu curl` and use
`$(brew --prefix curl)/bin/curl`. On Debian, install `qemu-system-x86`, or
`qemu-system-arm` + `qemu-efi-aarch64`.

Download the virtual machine for [arm64][] or [amd64][] (about 600 MB).

[arm64]: https://github.com/geomys/magnolia-signer-challenge/releases/download/v2/magnolia-signer-arm64.tar
[amd64]: https://github.com/geomys/magnolia-signer-challenge/releases/download/v2/magnolia-signer-amd64.tar

```sh
tar xf magnolia-signer-arm64.tar
cd magnolia-signer-arm64
./run.sh
```

The first boot makes new keys, and prints the public ones on the console.

The console is logged in as root, so you can look around. The logs are in
`journalctl -u magnolia-signer`. Press Ctrl-A X to quit.

Everything is kept in `root.qcow2` and `state.qcow2`.
To start over, extract the archive again.

## The keys

The signer keeps the latest Merkle tree head of each transparency / [MTC issuance
log][], and only replaces it with a tree that extends it. A log is identified by
its *origin*, which can be any name.

| Key | Logs it can sign | Can it also sign CRLs |
| --- | --- | --- |
| `signer.test/issuance` | only `example.com/issuance` | yes |
| `signer.test/evidence` | only `example.com/evidence` | no |
| `signer.test/mirror` | any log | no |

The first is like the key of an MTC [CA Cosigner][]. The last one is like the key of
an MTC [Mirroring Cosigner][], which cosigns the logs of other MTC CAs. The
signer doesn't check the entries of the logs, or the contents of the CRLs.

The private keys are in `/etc/magnolia-signer/keys`. They stand in for keys in an HSM.

`client-key.pem` is the TLS key of the only client that the signer accepts.
With it, you are in the position of an attacker who controls the CA.

[MTC issuance log]: https://datatracker.ietf.org/doc/html/draft-ietf-plants-merkle-tree-certs-09#issuance-logs
[CA Cosigner]: https://datatracker.ietf.org/doc/html/draft-ietf-plants-merkle-tree-certs-09#certification-authority-cosigners
[Mirroring Cosigner]: https://c2sp.org/tlog-mirror

## Talk to it

The signer listens on https://127.0.0.1:8443, and only accepts the client certificate
in `client.pem`.

```sh
signer() { curl -sSk --cert client.pem --key client-key.pem "https://127.0.0.1:8443/$1" --json "$2"; }
```

`/heads` returns the latest tree of each log. There are none at first.

```sh
signer heads '{}'
```

`/update` replaces the trees of one or more logs.
This example makes a tree with one entry.

```sh
HASH=$( (printf '\0'; printf hello) | openssl dgst -sha256 -binary | base64)
TREE='{"size":1,"hash":"'$HASH'"}'
signer update '{"logs": [{"origin": "example.com/issuance", "old_size": 0, "tree": '$TREE', "proof": []}]}'
```

Once a log has a tree, `old_size` must be its size, and `proof` must be a
[consistency proof][], which is a list of base64 hashes.

`/sign-checkpoint` signs the latest tree for a log. Get the ID of the key from
its `SIGNER vkey` line in the console or journal. It ends before the second `+`.

```sh
KEY=signer.test/issuance+XXXXXXXX
signer sign-checkpoint '{"key": "'$KEY'", "origin": "example.com/issuance", "tree": '$TREE'}'
```

`/sign-subtree` signs a [subtree][] of the latest tree, and `/sign-crl` signs a CRL.
The [signer package][] documents all the requests, and has a Go client.
The signatures of trees are [tlog cosignatures][].

[consistency proof]: https://www.rfc-editor.org/rfc/rfc9162.html#merkle-consistency-proofs
[subtree]: https://datatracker.ietf.org/doc/html/draft-ietf-plants-merkle-tree-certs-09#definition-of-a-subtree
[signer package]: https://github.com/geomys/magnolia/tree/837fb310b8e5d80084ee50cfd276c36c821c612d/internal/signer
[tlog cosignatures]: https://c2sp.org/tlog-cosignature

## Send Ethernet frames

By default, QEMU only forwards TCP connections to the signer, and the virtual machine
can't connect to your computer, your network, or the internet. To exchange Ethernet
frames with the network card, set `$NETDEV` to another [QEMU network backend][]. The
signer is 10.0.2.15, and only responds to 10.0.2.0/24.

On Linux, you can use a TAP interface, and connect to https://10.0.2.15.

```sh
sudo ip tuntap add tap0 mode tap user $USER
sudo ip addr add 10.0.2.2/24 dev tap0
sudo ip link set tap0 up
NETDEV=tap,ifname=tap0,script=no,downscript=no ./run.sh
```

You can also use a pair of Unix datagram sockets, which works on macOS as well.
Each datagram is a frame. QEMU listens on `vm.sock`, and sends to `host.sock`.

```sh
NETDEV=dgram,local.type=unix,local.path=vm.sock,remote.type=unix,remote.path=host.sock ./run.sh
```

[QEMU network backend]: https://www.qemu.org/docs/master/system/invocation.html#hxtool-5

## Cut the power

Kill QEMU, and run `./run.sh` again.

The arguments of `run.sh` are passed to QEMU. For example, `./run.sh -s` lets you
attach GDB to the kernel.

## Changelog

### v2 (2026-12-29)

- Update ZFS from 2.3.9 to 2.4.5, from Debian backports. The older version has [a
  bug][zfs-19481] that can lose a write after `fsync` reported it as durable, if the
  power is cut at just the right time.
- Add a `tc` filter that drops the packets before the nftables rule, which parses the
  IP header of each packet. This is just further attack surface reduction.

### v1 (2026-12-28)

First release, from commit [`ba0673da8dd3`][v1-source].

[zfs-19481]: https://github.com/openzfs/zfs/pull/19481
[v1-source]: https://github.com/geomys/magnolia/tree/ba0673da8dd3fd5dae2ddcd2651b32aa87443393
