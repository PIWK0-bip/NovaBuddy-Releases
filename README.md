# NOVA Local Releases

This repository hosts **official Public-channel NOVA Local releases only**.

- Source code and CI: [PIWK0-bip/NovaBuddy](https://github.com/PIWK0-bip/NovaBuddy)
- Public release assets: GitHub Releases in this repository
- Insider builds: never publish them here

## Release assets

Each signed Public release draft contains:

- `NOVA-Local-Public-win-x64.zip` — Windows x64 companion package containing the NOVA Local executable and required local backend files
- `release-manifest.json` — version, channel, platform, asset name, SHA-256, byte length, source commit, signing algorithm and key identifier
- `release-manifest.sig` — detached RSA-PSS/SHA-256 signature envelope

The detached signature is calculated over the exact UTF-8 bytes of `release-manifest.json` without a byte-order mark. The signature envelope identifies the algorithm and SHA-256 fingerprint of the SubjectPublicKeyInfo used for signing. Clients must pin an independently distributed trusted public key and verify the signature before trusting any manifest field. The package SHA-256 and exact byte length must then be checked before installation.

## Publication policy

CI creates **draft releases only**. The manifest uses `signatureStatus: signed-draft`, which the client verifier explicitly rejects for installation. A signed draft is not an update feed and is not available to ordinary users. Promotion must produce a new manifest with `signatureStatus: published` and a fresh detached signature over those exact new manifest bytes; simply toggling the GitHub draft flag is insufficient. Do not publish a draft until the local companion contains a tested trusted-key verifier and safe updater.

The updater must fail closed: reject unknown key IDs, invalid signatures, unsupported schema versions, non-Public channels, unexpected asset names, invalid version transitions, mismatched package hashes, and mismatched package sizes.

Never upload Insider packages, private keys, account tokens, or staff grants to this repository.

## Signing key custody

The RSA private key is supplied to source-repository CI only through the `NOVA_PUBLIC_RELEASE_SIGNING_PRIVATE_KEY` Actions secret. The release repository must never contain the private key. The matching public key must be pinned in the client through a reviewed source change before any release is promoted.

The signing key must be backed up securely and rotated only through a planned client trust-key transition. Never paste the private key into chat, source code, workflow logs, or this repository.

## Current status

Public packages can be built and their manifests signed in CI once the required secrets are configured. The NOVA Local trusted-key verifier, automatic download/installation, restart, rollback, and release promotion are still pending. Until those stages pass tests, every release remains a draft.
