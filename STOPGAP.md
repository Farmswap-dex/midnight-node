# node 2.1.101 + `validate_guaranteed_execution` v3 — unofficial stop-gap

**Not an official Midnight release.** Maintained by Farmswap until Midnight publishes node 2.1.300. Use it at your own
risk, and switch to the official release as soon as it is out.

## The problem

On 2026-12-11 Midnight mainnet enacted runtime `spec_version` 2001300 after block #3840914 (Preprod did the same at
#3762640 on 2026-12-08). That runtime imports one host function no public node provides:

```
runtime requires function imports which are not present on the host:
'env:ext_ledger_9_bridge_validate_guaranteed_execution_version_3'
```

Every self-hosted node on the latest public release (`midnightntwrk/midnight-node:2.1.101`) stops there and then logs
`block has an unknown parent` forever. Block producers and Blockfrost run node `2.1.300`, which has not been published
(see midnightntwrk/midnight-node#2576, midnightntwrk/servicedesk#378 and the "not published yet" note in
midnightntwrk/midnight-docs#1788).

## The change

One commit on top of tag `node-2.1.101`: `ledger/src/host_api/ledger_9.rs` gains
`#[version(3, register_only)] fn validate_guaranteed_execution`, same signature as v2.

- We compared the host imports of the old and new runtime (the new one is in block #3840914): this is the **only**
  new host function; every other import already exists in 2.1.101 with the same signature.
- Midnight's real v3 is not public. In 2.1.101, v2 already nets intra-transaction UTXOs, so the real change is unknown.
  This v3 therefore **skips the guaranteed-part UTXO check** (`check_utxos = false`). That is safe for a node that only
  follows the chain: the function only answers Ok/Err and writes nothing, producers already accepted every transaction
  they put in a block, and every imported block must still match the producers' state root.
- `register_only`: a wasm runtime built from this tree still binds v2, exactly like 2.1.101. Nothing else changes.

**Do not use this node to produce or author blocks.** A lenient check is fine for following, not for validating.

## Build

In an `amazonlinux:2023` container (the OS of the official image, so glibc matches):

```sh
git clone -b node-2.1.101-v3-stopgap https://github.com/Farmswap-dex/midnight-node && cd midnight-node
docker run --rm -it --memory 10g -v "$PWD":/src -w /src amazonlinux:2023 bash
# inside the container:
dnf -y install gcc gcc-c++ clang clang-devel llvm make git openssl-devel cmake perl unzip tar gzip findutils which pkgconf-pkg-config zlib-devel
curl -sSL -o /tmp/protoc.zip https://github.com/protocolbuffers/protobuf/releases/download/v29.3/protoc-29.3-linux-x86_64.zip && unzip -o /tmp/protoc.zip -d /usr/local
curl -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain none && . ~/.cargo/env
export SKIP_WASM_BUILD=1 SQLX_OFFLINE=true CC=clang CXX=clang++ CARGO_PROFILE_RELEASE_DEBUG=0
cargo build --locked --release -p midnight-node -j 8
# result: target/release/midnight-node
```

- `CARGO_PROFILE_RELEASE_DEBUG=0` matters: with the repo's default debug info the ledger crate alone needs more than
  10 GB of RAM. It only drops debug info.
- `SKIP_WASM_BUILD=1`: mainnet loads its runtime from the chain spec in `res/`, not from a compiled-in wasm.
- About 10 minutes on 8 cores. The binary reports version `2.1.101-00000000000`.

## Run

Recreate your node container from the **same official image** `midnightntwrk/midnight-node:2.1.101`, with the same
environment and volumes as before, plus one bind mount:

```
-v /path/to/target/release/midnight-node:/midnight-node:ro
```

Keep your database; no resync is needed. The node imports past #3840914 within minutes.

## Check

Compare a few block hashes after #3840914 with a trusted source, e.g. Blockfrost's RPC:

```sh
curl -s localhost:9944 -H 'content-type: application/json' \
  -d '{"id":1,"jsonrpc":"2.0","method":"chain_getBlockHash","params":[3840915]}'
# mainnet #3840915 = 0xea0d7f279df7b033b47aef1cb4da366e7d35e26c447a2214ba3840cc6acb02a4
```

## When 2.1.300 is published

Drop the bind mount and run the official image. It uses the same database.

## Licence

Apache-2.0, as upstream (see `LICENSE`). The modified file is marked with a comment.
