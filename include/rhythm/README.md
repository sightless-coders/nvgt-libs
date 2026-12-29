# rhythm

A pure-[NVGT](https://nvgt.dev) rhythm-game engine (AngelScript, no plugins). It covers the
whole pipeline: offline audio analysis, a real-time beat clock, a note/judgment/scoring layer,
audio-cue sequencing, and two human-authorable chart formats. It is audio-first: you can build
complete games with no graphics.

Written by Soham Mondal (sightless-coders). The walkthrough that came with it is
`documentation.html` in this folder.

## Layout

```
rhythm_engine.nvgt            umbrella include - #include "rhythm/rhythm_engine.nvgt", use the rhythm:: namespace
includes/
  analysis.nvgt        audio_analyzer: BPM, onsets, silence trim, loop points (FFT-based, offline)
  conductor.nvgt       conductor (song/clock -> beats/bars) + metronome
  chart.nvgt           beatmap: notes (taps + holds), judgment windows, scoring, combo, rank
  sequencer.nvgt       schedule audio cues on the beat; call-and-response; count-in
  sfx.nvgt             poly_sound (round-robin voices) + synthesized tones
  patterns.nvgt        grid DSL + cue_library (cues/patterns; RHRE data.json import)
  minigame.nvgt        minigame framework tying conductor+sequencer+beatmap+cue_library together
  chart_io.nvgt        load chart JSON  {bpm, ticks_per_beat, events:[...]}
  rr_format.nvgt       load "Rhythm Rage" .lvl text charts
  loops.nvgt           apply silence-trim / loop points to a live sound (non-destructive)
documentation.html    the friendly walkthrough, with more examples
```

Everything is under the `rhythm::` namespace. `#include`s are deduped by NVGT, so files may
cross-include safely. From a script in this repository, include it with the repository's
`include/` on the search path:

```
#include "rhythm/rhythm_engine.nvgt"

using namespace rhythm;
```

## Quick start

```c
#include "rhythm/rhythm_engine.nvgt"
using namespace rhythm;

void main() {
    show_window("my rhythm game");
    sound song; song.load("song.mp3");

    minigame mg;
    mg.set_tempo(120, /*first-beat ms*/0, /*beats per bar*/4);
    // add notes by beat (taps) or holds:
    for (int b = 0; b < 32; b++) mg.chart.add_beat(mg.cond, b, 0);

    mg.start(song);                 // or mg.start(null) for a fixed-tempo, songless game
    while (!key_pressed(KEY_ESCAPE)) {
        wait(2);
        mg.update();                // advance clock, fire cues, auto-miss
        if (key_pressed(KEY_SPACE)) mg.input(0);   // tap; holds: input_hold_press + input_release
    }
    string grade = mg.rank();       // "Try Again" / "OK" / "Superb"
}
```

## Core objects

- **conductor** - the clock. `song_time_ms()` reads the audio cursor (the correct clock for
  sync). Musical math: `beat()`, `bar()`, `beat_in_bar()`, `time_of_beat()`,
  `time_of_bar_beat(bar,beat)`, `ms_per_bar()`, `bars_to_ms()`, `set_grid(bpm,downbeat_ms,beats_per_bar)`.
  Calibration: `offset_ms` (POSITIVE = chart plays LATER). Songless: `use_manual_clock`.
- **beatmap** (`mg.chart`) - `add(ms)`, `add_beat(cond,beat)`, `add_hold(...)`, `add_hold_beats(...)`.
  Input: `press(ms,lane)` / `release(ms,lane)` (holds), `update(now)` auto-misses.
  Stats: `score`, `combo`, `max_combo`, `accuracy`, `counts[JUDGE_*]`. Windows: `chart.windows`.
- **sequencer** (`mg.seq`) - `at(ms,id)` / `at_beat(cond,beat,id)`; `on_event` funcdef.
- **minigame** - `set_library`, `place(patternId,beat)`, `input(lane)`, `input_hold_press/release`,
  `on_judged` / `on_cued` hooks, `finished`, `rank()`.
- **cue_library** - cues (sound + duration + role AUTO/INPUT) and patterns; `load_rhre_json(path)`,
  `load_sounds_from_folder(dir, ext)`, `set_cue_sound`, `flatten(patternId)`.
- **poly_sound** - `load`/`load_tone`, `play(pan,pitch)` (overlapping voices).

## Authoring formats

**Rhythm Rage `.lvl`** (ms-based, human-friendly): `load_rhythm_rage(mg, path, sfxFolder)`.

```
GameName
music name=song volume=-7
misc reaction=100                 # hit window (ms)
play   name=out  time=6850 alias=d1     # auto-played cue
action key=space name=chomp time=8000 alias=d2   # input note (player hits)
! d1,d2 10286                     # re-instance the (out,action) pair anchored at 10286
```

**Chart JSON**: `load_chart(mg, path)`.

```json
{ "bpm":120, "ticks_per_beat":48,
  "events":[ {"beat":2.0,"cue":"potHit","input":true,"lane":0,"hold":false,"end":0} ] }
```

## Gotchas (learned the hard way)

- A **loaded `sound` is resampled to the engine rate (~48000 Hz)**, so its datasource frames are
  NOT the file's native frames. Apply trims/loops in **ms**.
- **Offline analysis is slow** (interpreted FFT, seconds per song) - cache results.
- Detected BPM/`offset` are estimates; expose a **live offset slider** (`cond.offset_ms`) for
  players to calibrate; a game's internal tempo may differ from an OST rip's real BPM.
- Sounds are **non-positional by default** (full volume); `poly_sound` is needed for rapid
  overlapping cues (a single `sound.play()` restarts and cuts itself).
- NVGT bits used: `string.split(delim)`, `parse_float/parse_double/parse_int`,
  `datastream.read()` (whole file), `key_pressed/key_released/key_down/key_up`,
  `spec::path(x).basename`/`.make_parent()`. `out` is a reserved word (don't name a var it).
- A machine with **no audio device** makes `sound.load_pcm` throw, so anything that builds tones
  at startup (`tone_pool`, `make_tones`) needs a `try`/`catch` around it. `examples/echo` shows
  the shape: it says so and stops instead of dying with a stack trace.

## Adding a game

1. Get the cue sounds into a folder; author a chart (`.lvl` by ear, or convert from a REAPER
   project / game data with a converter, or build a `cue_library`).
2. `load_rhythm_rage` / `load_chart` into a `minigame`; `mg.start(song)`.
3. Route input each frame; play `mg.lib` cue sounds on hit; show `mg.rank()` at the end.

`examples/echo` in this repository is a complete game built this way, with no audio files at all:
every tone is synthesized and the whole chart lives in `echo.chart.json`.
