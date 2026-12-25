# NOVA Desktop Releases

This repository hosts **official Public-channel NOVA Desktop releases only**.

- Source code and CI: [PIWK0-bip/NovaBuddy](https://github.com/PIWK0-bip/NovaBuddy)
- Public release assets: GitHub Releases in this repository
- Insider builds: never publish them here

## Release assets

A Public release is expected to contain:

- `NOVA-Desktop-Public-win-x64.zip` — self-contained Windows x64 package
- `release-manifest.json` — version, channel, runtime, asset name, SHA-256 and publication metadata
- `release-manifest.sig` — detached signature, required before a release can be promoted from draft to public

The updater must fail closed: it must not install a release if the manifest signature, channel, version policy, or package hash cannot be verified.

## Publication policy

CI initially creates **draft releases** only. A draft is not an update feed and is not available to ordinary users. Publishing it requires successful signing and verification checks. Never upload Insider packages, private keys, account tokens, or staff grants to this repository.

## Current status

The repository is the dedicated Public distribution target. Automatic updater installation, signed manifests, and promotion from draft to published release are separate implementation stages and must be completed before enabling automatic updates.
