# Animation source fixture (reconstructed 0.14.3 pack)

This directory is a package-local test fixture used by `test/client-static.test.js`
to verify the committed `client.js` and `client.anims.{human,cat,dog}.js` artifacts
without depending on a sibling private checkout.

- `anim/{human,cat,dog}/manifest.json` — the 12-clip manifests, with `anim.clips`
  keys sorted alphabetically; `license` matches the embedded 2026-11-22 pixel art.
- `anim/{human,cat,dog}/<clip>/...` — all 212 source PNG frames.
- `characters/{pet-tinglan-anim,pet-cat,pet-dog}/regions.json` — the three regions
  documents.

Reconstruction evidence:

- Every frame was recovered byte-for-byte by matching the SHA-256 values in
  `scripts/spec/anim-spec.json` (`sourceFrames`) against the public
  `PerryLink/famling` tags/commits (`famling-pet-v0.1.0` through `v0.2.4`, plus
  the 2026-11-26 art commits). The bytes are identical to those public art files
  under CC BY-NC-SA 4.0; see the repository `LICENSE-ART`.
- The 12-clip clip metadata matches the 0.14.3 source manifests; sorting the
  clip keys reproduces the committed `source-sha256`
  `24130b10c82346fb5efdd88153bd6458567d143cfd3bb51458827cb90da33b71`.
- `node scripts/verify-anims.mjs` with
  `FAMLING_ANIM_DIR=test/fixtures/anim-source/anim` reproduces the committed
  embedded ANIMS/SPRITES, and `test/client-static.test.js` asserts this.

The sibling private `desktop-games` checkout is intentionally not read by
default; use `FAMLING_ANIM_DIR` or `FAMLING_REQUIRE_PRIVATE_ANIM=1` to opt in to
a private-asset byte cross-check.
