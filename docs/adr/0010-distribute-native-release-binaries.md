# Distribute native release binaries

Status: accepted  
Updated: 2026-12-16

## Decision

Create the release as a draft with its tag before building native archives.
Attest the five archives, installer, and formula with GitHub build provenance,
then upload and verify the complete asset set before publishing. Publication
locks the immutable release. A retry can replace known assets only while the
release remains a draft; it rejects published releases and unexpected assets.
Run manual retries from the release tag so workflow and build source identities
match. The tag is created once by Release Please and never moved.

Publish native archives and SHA-256 checksums on GitHub Releases. Offer the
existing Sebastian Software Homebrew tap and a shell installer for macOS and
Linux. Keep source installation through Cargo available from Git and local
checkouts. The release workflow needs no crates.io credentials because mise
and the other binary installers use GitHub release assets.

The installer defaults to the latest release and `~/.local/bin`, accepts a fixed
version and destination, verifies the checksum, and checks that the binary runs
before replacing an installation. It does not use sudo or edit shell profiles.
CI examples pin a version. The tap verifies its formula through an actual install.

Keep the project below 1.0 while its contracts are still developing. Breaking
changes advance the minor version. The first installable Rust/YAML release is
0.3.1. Release 0.3.0 was held back after a version-output mismatch was found in its installer; its tag stays intact.

## Rationale and consequences

Repositories using Rust or other languages can consume mdtheme without adding
Node configuration or compiling the CLI. Release archives are platform-specific;
unsupported platforms can build from source. Checksums share the release's trust
boundary and do not provide independent signing. GitHub artifact attestations
provide the separate workflow provenance check.

Shared infrastructure guidance does not bundle mdtheme or choose one CLI version
for every consumer. Each project owns an exact tool version.
Installations for different versions coexist outside the repository. Local
checks, pre-push, and CI must resolve the project's version explicitly; an
arbitrary global binary on PATH does not satisfy that contract.

Tool installation is an explicit setup operation. Checks must fail on a missing
or mismatched version without installing a replacement or falling back to a
system binary. A tool manager owns downloading, version storage, and resolution;
the project owns its repository conventions and validation. Shared guidance
lives in project-infra; no metadata stamp or standards CLI is required.

## Accepted implementation: scoped mise pilot

Use mise's GitHub backend in this repository's pilot for project-owned version
selection before
building a custom launcher or making mise an organization-wide requirement.
The inspected repositories use exact CI pins but do not establish an existing
shared local tool manager. mise introduces a setup dependency, but could avoid
maintaining our own platform selection, cache, and version resolver.

The scoped pilot is accepted and adopted by the Ferramenta family projects.
The pilot must prove platform selection, checksum verification, concurrent project
versions, and failure without downloads or global fallback. The mdtheme source
repository must retain Cargo checks for the current code even if a released CLI
is used to generate its README. See the
[historical standards integration proposal](https://github.com/sebastian-software/mdtheme/blob/ecf62ed/docs/standards-integration.md#project-version-proposal)
for the original evidence, boundaries, and acceptance criteria. The current
[standards integration](../standards-integration.md) records native ownership.

The executable pilot is documented in [project tools](../project-tools.md).
Its source-build gate remains independent of the released CLI pin. On 2026-09-11, published releases 0.3.1 and 0.4.0 resolved independently
and ran offline in the same mise data directory. All five 0.4.0 platform locks
matched the published SHA256SUMS; the macOS ARM64 binary was installed and
executed locally. CI builds the other release platforms.

## Amendment log

- 2026-12-16: Removed the unused crates.io publication option. Cargo installs
  from source still work, but `cargo install mdtheme` requires a registry
  release that we do not provide.
- 2026-11-10: Retired standards CLI ownership and the metadata stamp while
  preserving project-owned mise pins, README generation, and native checks.
