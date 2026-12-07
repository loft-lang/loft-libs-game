# `audio`: crafted OGG stated frame count wrapped 32-bit PCM buffer size

## What was wrong

On 32-bit targets (WebAssembly / browser exports and the Tanmatsu handheld), an OGG Vorbis stream whose final page granule position claimed more than `2^28` frames wrapped `frames * channels * sizeof(float)` in 32-bit `size_t` arithmetic during allocation while the decode loop wrote past the small buffer.

## Who could reach it and how

Anyone supplying an untrusted `.ogg` audio asset to a loft game running in a browser (`--html` / `--native-wasm`) or on a 32-bit device.

## Cause in the code

`audio/c/audio_engine.c` computed the PCM float buffer size from the stream's reported sample frame count and channel count using `size_t` multiplication without first rejecting frame counts that overflow a 32-bit allocation.

## Cure

`audio/c/audio_engine.c` refuses any OGG clip reporting more than `2^28` frames (about 66 minutes at 48 kHz, 2 GiB stereo float PCM) before computing the byte size or allocating memory.

Fixed in `loft-libs-game` commit `a8d8c33981` (PR #37, `e878072bbd`), published as `audio` `0.2.5` (`tag: audio-v0.2.5`, `2026-11-20`); crafted-granule test landed on `main` in `8225ce9d8f` (PR #43).

## Tests that guard it

- `audio/tests/stated_length.loft` — `test_a_stated_length_past_the_bound_is_no_clip`, `test_a_stated_length_within_the_bound_loads`, and `test_the_rewrite_keeps_a_stated_length` (rewrites an OGG page's granule position and CRC to `2^28 + 1` frames and verifies refusal on interpreter, `--native`, and `--width 32`).
