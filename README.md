<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# loft-libs-game — game-system libraries for loft

Multi-package chunk repo for **runtime game services** — time, input,
audio bus, particles, 2D physics.  Each subdirectory is an independent
loft package published to the registry under its own name.

Per the chunked-repo design in
[loft's lib_plans/12-library-extraction/](https://github.com/jjstwerff/loft/blob/main/doc/claude/lib_plans/12-library-extraction/README.md)
§ Chunk grouping, and the 6-chunk topology in
[LAVITION.md](https://github.com/jjstwerff/loft/blob/main/doc/claude/LAVITION.md)
§ Library model.

## Why this chunk exists

These libraries form the **runtime game services** layer: the fixed
simulation step (`fixstep`), calendar arithmetic (`time`), per-frame
inputs (`input`), a session's input on a tape (`replay`), procedural visual effects
(`particles`), and dynamics (`physics_2body`).  They sit between the
hex-world data model ([loft-libs-world](https://github.com/loft-lang/loft-libs-world))
and the rendering / windowing stack ([loft-libs-graphics](https://github.com/loft-lang/loft-libs-graphics))
— consumed by every game, used by the editor itself, but **not**
required for non-game consumers (data processors, asset packers,
servers).

Bundling them together means each release ships a co-versioned set;
games don't have to chase mutually-compatible point versions across
4-5 separate repos.

## Packages

| Subdir | Package | Status |
|---|---|---|
| `time/` | time | ✅ date/time arithmetic, `DateTime` / `Duration` |
| `fixstep/` | fixstep | ✅ the fixed simulation step: clock, bank, one-shot timer, ease |
| `input/` | input | ✅ named actions and axes over `graphics`' keys and mouse, with per-tick edges |
| [`replay/`](replay/) | replay | ✅ a play session's input on a tape with each frame's time, played back exactly |
| [`screen/`](screen/) | a small frame on the machine's screen, scaled up, with the keys of its window — an X11 window, a Tanmatsu display |
| `particles/` | particles | (planned, lib_plans/future/27) |
| `physics_2body/` | physics_2body | (planned, lib_plans/future/26) |
| `audio_bus/` | audio_bus | ✅ buses that multiply, and a duck that restores exactly |
| `audio/` | audio | ✅ clips, voices and one mix — the engine and its render, the same on every target |

## License

LGPL-3.0-or-later for every package in this chunk.  See `LICENSE`.
