<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# replay — a play session on a tape, played back exactly

```sh
loft install replay
```

Pure loft, **no dependencies**.  A game reads its input once a frame; this keeps each frame's
input — the keys down, the pointer, the mouse buttons, the wheel, the text typed — on a tape
**together with how long the frame took**, and plays it back frame for frame.

## The invariant

> **A replay hands the game the frames it read, in order, each with the time it took.**

A game whose simulation steps by the frame's time, and takes that time from the tape on replay
as it took it from its clock while recording, repeats the session exactly.  That is what makes
an action scene replayable: a fight, a chase, a jump timed to a frame comes out the same on a
fast machine and a slow one, because no step sees a time the first run did not.

The library reads no device and no clock.  Where the input comes from — a `graphics` window,
`screen`, `input`, a gpu device, a terminal — is the game's, and so is the clock; the tape is
the same for all of them.

## The doors

| the case | the door | example |
|---|---|---|
| a frame's input | `Frame`, `frame_new(dt)`, `key_down` | `@RPL-001` |
| record a session | `recorder_new()`, `record(f)`, `frames()`, `elapsed()` | `@RPL-001` |
| record to a file as it goes, so a crash keeps the tape | `recorder_to(path)` | `@RPL-006` |
| say what the session started from | `note(key, value)`, `note_of(key)` | `@RPL-002` |
| the tape as text | `tape()` | `@RPL-003` |
| play a tape back | `player_of(text)`, `player_load(path)`, `next()`, `pl_frame`, `more()`, `played()`, `duration()` | `@RPL-001` |
| a tape that does not read | `pl_why`: the line and what is wrong | `@RPL-004` |
| replay at the recorded pace | `elapsed()`, `due_in(since)` | `@RPL-005` |

Each example is a test in `tests/01-tape.loft`; `docs/01-getting-started.loft` records a little
runner and replays it.

## The tape

Text, one line a frame, so it can be read, compared and written by hand:

```
replay 1
note place "orbury"
16667 +119 p 320 200
16702
16650 -119 +32 b 1 w -1 t "a b"
```

A frame's line starts with its time in microseconds, then what changed since the frame before:
`+K` / `-K` key K down / up, `p X Y` the pointer (-1 -1 off the window), `b N` the buttons
held.  `w N`, the wheel's turn, and `t "…"`, the typed text as a JSON string, belong to that
frame alone.  `note <name> "<text>"` is the caller's; `#` starts a comment.

## What it does not do

- **It keeps what the game read, not every event.**  A key pressed and let go between two frames
  never reached the game and is not on the tape.  A game that wants it reads its window's events
  and hands them in as frames of their own.
- **It does not make a game deterministic.**  A replay repeats the session only when the game's
  state follows from its starting point, its input and its frame times alone.  A game that seeds
  its randomness from the clock notes the seed (`note`), and starts the replay from it.
