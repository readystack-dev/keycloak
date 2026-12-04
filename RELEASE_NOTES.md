# Keycloak 26.8.2 — ReadyStack release `26.8.2-CE-ubuntu24.04-r8`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/keycloak:26.8.2-CE-ubuntu24.04-r8` (linux/amd64). Index digest `sha256:ea821eaec9abae9e5c4b7c8c486db3261f96adfbc8fc3718788bc81e243c3de6` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:cfbec335f0e5c04b6a283f9dc98934605cf7e2fcc4319039d955b885084b4873` [`TARGET_DIGEST.txt`].
- **Upstream:** Keycloak 26.8.2 built from source at `26.8.2` of https://github.com/keycloak/keycloak — upstream notes: https://github.com/keycloak/keycloak/releases/tag/26.8.2 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `keycloak`.
- **Build:** `source-rebuild-java`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `26.8.2-CE-ubuntu24.04-r7`.

## What changed in this release

- Upstream version unchanged (26.8.2); ReadyStack rebuild.
- Keycloak 26.8.2 is unchanged from the release this supersedes (26.8.2-CE-ubuntu24.04-r7); this release rebuilds it. Changes: libssl3t64 moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1); openssl moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1). Settings, ports and the database are those of 26.8.2-CE-ubuntu24.04-r7: replace the container with this image, connected to the same database.

## Security status at release (measured 2026-12-03)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `keycloak` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/keycloak:26.8.2-CE-ubuntu24.04-r8` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:cfbec335f0e5c04b6a283f9dc98934605cf7e2fcc4319039d955b885084b4873`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 4 of 4 use cases passed (4 authored) against a container of this image started with `start --optimized --hostname=localhost` after the image name (the image has no default command) [`docs/validation/test-results.json`]. The image has no default command (with no arguments `kc.sh` prints its usage and exits).

## Known issues

- None recorded.

## Defects fixed

- 14 problems found before release and fixed before it shipped (14 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/keycloak:26.8.2-CE-ubuntu24.04-r8
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

