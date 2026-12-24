# Changelog

## [Unreleased]

## 0.14.7 — 2026-12-24

- Compatibility: align with DeepSeek Harness 0.4.0-alpha.1 (`dsh-v0.4.0-alpha.1`); refresh devDependencies/toolchain pins, append-only peer/engines clauses, and the five-language README verification stamps.


> DSH compatibility and release notes for `dsh-famling`. Earlier versions are recorded by the git tags and the release evidence in `PLUGIN-MANIFEST.json`.

## 0.14.6 — 2026-12-23

- Maintenance release: sync the latest repository state, metadata and documentation.

## 0.14.5 — 2026-12-21

- Maintenance release: sync the latest repository state, metadata and documentation.

## 0.14.4 — 2026-12-18

### Changed

- DSH compatibility: verified against DeepSeek Harness `dsh-v0.3.0-rc.4` (2026-12-18). The offline contract gate `node scripts/verify-dsh.mjs --dsh-version 0.3.0-rc.4` passes all checks, `engines.dsh` already admits the 0.3 line, and `dsh.compatibility.dshReleases` now records `0.3.0-rc.4` as `compatible` while keeping only the newest three rows (`0.2.2-rc.5` leaves the matrix by the documented keep-three rule).
- Real-host smoke evidence for a browser-driven Web profile remains the `0.2.2-rc.4` run recorded in `test/dsh-host-smoke.evidence.json`; this release round had no Linux Chromium available, so the rc.4 row rests on the offline contract gate.
- No runtime code, client bundle or content-format change.
- Release hygiene: `CHANGELOG.md` is now part of the packed set (listed in `ALWAYS_PACKED` alongside `package.json` / `README.md` / `LICENSE`); `PLUGIN-MANIFEST.json` regenerated for 0.14.4.

### Updated

- Version carriers synced to 0.14.4 via `node test/version-truth.test.js --write` (client constants, README, LEGAL-NOTICE, locale metadata, package-lock).
- README: added the verification sentence after the intro block and refreshed the compatibility/known-limitations and `--dsh-version` example text.
- `docs/DSH-COMPATIBILITY.md`: rc.4 matrix row, example and keep-three note.
