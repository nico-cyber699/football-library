# Release contract — protocol 1 (development)

Registry location:
`https://raw.githubusercontent.com/nico-cyber699/football-library/main/latest.json`

The detached signature is `latest.json.sig` (raw 64-byte Ed25519 signature over the exact UTF-8 bytes of latest.json). Publish a signature only after the repository owner has generated a signing key locally and the stable launcher has been built with the corresponding public key. Keep the private key offline and out of this repository. The bootstrap registry intentionally contains no releases and is unsigned; a production launcher must refuse it.

A future qualified registry contains an integer `sequence` (monotonically increasing), `registry_version: 1`, `product: "football-library-acquisition"`, `status: "qualified"`, and a `releases` array. Each admitted entry describes:

- `version`: three-part numeric acquisition version;
- `protocol_min`, `protocol_max`: supported launcher protocol integers;
- `library_schema`: independently versioned output contract;
- `platform`: windows-x64;
- `tag`: immutable GitHub release tag;
- `asset`: a single safe basename ending in .zip;
- `size_bytes` and `sha256`: exact asset size and SHA-256;
- `status`: qualified.

The launcher must verify the signature before parsing or acting, enforce the product/protocol/schema/platform contract, select the highest compatible qualified version, reject older registry sequences than previously accepted, construct an HTTPS release URL only within the configured repository, enforce bounded downloads and archive extraction, verify exact size/hash, and execute only the validated entry point. Keep a verified last-known-good module and working database; an unsuccessful refresh must not invalidate them. An unsigned registry, arbitrary download URL, incompatible module, or unavailable source must never trigger execution. These are implementation requirements, not a claim that the current Revision 2 launcher implements them.

Before initial publication: inspect the actual data-1.26.0 publisher archive, adapt and qualify the acquisition module on real data, verify stable SQLite output, exercise update/rejection/rollback tests, and perform a native Windows installation. Sign and publish the module only after these gates pass. The publisher archive and private development inputs are not release assets.
