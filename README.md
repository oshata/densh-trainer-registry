# Densh Trainer Community Registry Template

This directory is a drop-in starter layout for a git-backed **Densh Trainer** registry
(see [docs/08-distribution-trust.md](../../docs/08-distribution-trust.md)).

## Layout

```
<registry-repo>/
├── INDEX.toml                           # immutable list of [[package]] entries
├── INDEX.toml.minisig                   # detached minisign signature by registry key
├── registry.pub                         # registry minisign public key (committed)
├── .github/workflows/registry-ci.yml    # copy of registry-ci.yml from this folder
└── packages/
    └── <trainer-id>/
        └── <version>/
            ├── trainer.toml
            ├── MANIFEST                 # canonical SHA-256 v1 manifest
            ├── SIGNATURE                # detached minisign signature by author key
            └── fixtures/                # optional .dtfx fixtures for CI replay
```

## Publishing a trainer (author workflow)

1. Generate your Ed25519 author signing keypair once (keep `~/.minisign/author.key` offline;
   pass `-E` on `minisign 2.x` so it generates an Ed25519 `RW...` key rather than SLH-DSA):
   ```sh
   minisign -G -E -p ~/.minisign/author.pub -s ~/.minisign/author.key
   ```
2. Stage the validated package into your clone of the registry and update `INDEX.toml`:
   ```sh
   densh-trainer publish ./my-trainer \
     --registry ./densh-trainer-registry \
     --key ~/.minisign/author.pub
   ```
3. Sign the generated `MANIFEST` externally (private keys never enter Densh Trainer):
   ```sh
   minisign -Sm packages/<id>/<version>/MANIFEST \
     -x packages/<id>/<version>/SIGNATURE \
     -s ~/.minisign/author.key
   ```
4. Open a pull request against the registry repo. CI validates `trainer.toml`, replays any
   fixtures, verifies `SIGNATURE` + `MANIFEST`, and prints a capability diff (`info --caps`)
   for reviewers.
5. On merge, a maintainer signs the updated `INDEX.toml` with the registry key:
   ```sh
   minisign -Sm INDEX.toml -s ~/.minisign/registry.key
   ```

## One-command first-party signing helper

Maintainers publishing the bundled first-party trainers can run the interactive helper
[`dist/sign-registry.sh`](../sign-registry.sh) from the Densh Trainer repo:

```sh
./dist/sign-registry.sh /path/to/densh-trainer-registry
```

It generates Ed25519 keys via `minisign -G -E` only when `~/.minisign/{author,registry}.key`
do not yet exist (prompting interactively for your passphrases), stages every bundled trainer
with `densh-trainer publish`, signs each `MANIFEST` → `SIGNATURE` and `INDEX.toml` →
`INDEX.toml.minisig`, and verifies every package with `densh-trainer package verify`.

## Installing from this registry (player workflow)

```sh
densh-trainer install <trainer-id> \
  --registry ./densh-trainer-registry \
  --registry-key ./densh-trainer-registry/registry.pub
```

Or use **Library → Install from registry…** in `densh-trainer-app`.

## Signing `0.1.x` release tarballs

Maintainers building a Densh Trainer release tarball can sign it in one step via
`dist/build-release.sh`:

```sh
DENSH_TRAINER_SIGN_KEY=/path/to/release.key ./dist/build-release.sh
```

Users verify a downloaded tarball offline before extracting:

```sh
densh-trainer package verify-file densh-trainer-0.1.10-x86_64-linux.tar.gz \
  --key release.pub
```
