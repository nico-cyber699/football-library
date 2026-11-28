# Football Library

Release distribution for the Football Library acquisition component.

The component downloads permitted independent football data directly from its publishers and constructs a local SQLite Football Library. The library is edition-independent. No populated game or football database, saved game, field mapping or game-ID crosswalk is distributed by this repository.

## Release status

No qualified acquisition release has been published yet. [latest.json](latest.json) is a bootstrap registry, not an instruction to execute software. An installer must accept only a signed release registry and a compatible, integrity-verified release artifact. Until a qualified signed release exists, automatic acquisition is unavailable through this channel.

## Release model

* The acquisition module has an independent version and installer-protocol compatibility range.
* Each versioned release identifies the Football Library output schema and supported Windows/Python environment.
* A signed registry pins the asset name, version, SHA-256 and byte length. The installer verifies the registry against a trusted public key embedded at build time, then verifies the asset before running it.
* The module stages and validates new data locally before replacing a previous valid library.
* The installer and module run as the current user; no administrator access is needed for ordinary library acquisition.
* Normal editing uses the local library offline. External-source licensing and attribution requirements remain applicable.

See [RELEASE_CONTRACT.md](RELEASE_CONTRACT.md) for the development release protocol.
