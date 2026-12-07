<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->
# Security write-ups

Each finding fixed in this repository is written up here once its fix has been installable
for a week ([SECURITY.md](https://github.com/loft-lang/loft/blob/main/SECURITY.md)): what was
wrong, who could reach it and how, the cause, the cure, and the tests that guard it.  Each of
those tests names its write-up.  `sec#N` is the number a finding had while it was private;
the reviews below cite findings by it.

| sec# | Write-up | Published issue |
|---|---|---|
| 15 | [`audio`: crafted OGG stated frame count wrapped 32-bit PCM buffer size](2026-11-audio-ogg-frame-overflow.md) | [loft-libs-game#50](https://github.com/loft-lang/loft-libs-game/issues/50) |
| 33 | [`audio`: vendored `stb_vorbis` trailed upstream v1.25 residue `alloca` and granule bounds](2026-11-audio-stb-vorbis-v125.md) | [loft-libs-game#51](https://github.com/loft-lang/loft-libs-game/issues/51) |
