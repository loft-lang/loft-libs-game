# `audio`: vendored `stb_vorbis` trailed upstream v1.25 residue `alloca` and granule bounds

## What was wrong

`audio` shipped `stb_vorbis` v1.23 (plus a local `CVE-2023-45682` sparse-decode guard), missing upstream v1.24/v1.25 fixes where a crafted OGG Vorbis header declaring a residue size larger than any audio block triggered an unbounded stack `alloca` crash (an OSS-Fuzz finding) and malformed granule positions were not clamped.

## Who could reach it and how

Anyone supplying a crafted `.ogg` file to a loft application or game using `loft-libs-game/audio`.

## Cause in the code

`audio/c/vendor/stb_vorbis/stb_vorbis.c` had been audited against numbered CVEs through v1.23, while upstream commits `98bc640`, `903c869`, and `56438ac` (released as `stb_vorbis` v1.24 and v1.25 without CVE IDs) bounded residue temporary allocations and granule position edge cases.

## Cure

`audio/c/vendor/stb_vorbis/stb_vorbis.c` and `audio/c/vendor/stb_vorbis/VENDOR.md` were updated to upstream `stb_vorbis` v1.25 while preserving the local sparse-codebook guard, and `VENDOR.md` pins the exact SHA-256 of the shipped file for `scripts/thirdparty.py --check`.

Fixed in `loft-libs-game` commit `56b756efe8` (PR #40, with `VENDOR.md` hash recorded in `da58777`, PR #41), published as `audio` `0.2.8` (`tag: audio-v0.2.8`, `2026-11-21`).

## Tests that guard it

- `audio/c/vendor/stb_vorbis/VENDOR.md` and `scripts/thirdparty.py --check` (verifies the vendored `stb_vorbis.c` pin and upstream commit floor; exercised across `audio/tests/stated_length.loft` and the `audio` test suite).
