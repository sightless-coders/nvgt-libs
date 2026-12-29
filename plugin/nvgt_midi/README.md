# nvgt_midi: MIDI files, live notes and a soundfont you can ship

Sam Tupy's MIDI plugin for NVGT, the same one he ships the source for with the engine. FluidSynth
under it, a SoundFont for the instruments, a MIDI file player, live note control, a tick sequencer
and MIDI keyboard input. Nothing here is a port: the plugin, its source and its docs are his.

What this folder adds is the two things the plugin needs before a game can use it: a soundfont that
is genuinely free to ship, and a demo that tells you whether the whole chain works on your machine.

## What is in here

```
lib/nvgt_midi.dll                     the plugin, built by Sam Tupy, zlib licence
lib/libfluidsynth-3.dll               FluidSynth 2.5.0, the shared build from the same release
soundfonts/GeneralUser-GS.sf2         a General MIDI bank: 128 instruments and 13 drum kits, 32 MB
soundfonts/LICENSE-GeneralUser-GS.txt its licence, as published by its author
demo/demo.nvgt                        the demo: a live arpeggio, a MIDI file, a channel override
demo/demo.mid                         the sixteen second tune the demo plays, written for this repo
```

## Copy it into NVGT

1. Put `nvgt_midi.dll` in NVGT's `lib` folder, the one beside `nvgt.exe`.
2. Put the soundfont wherever your game keeps its sounds. The demo looks for it in
   `soundfonts/` and beside itself, and takes a path as its first argument.
3. At the top of your script: `#pragma plugin nvgt_midi`.

`libfluidsynth-3.dll` is the shared FluidSynth from Sam's release. **The plugin does not load it**:
FluidSynth 2.5.2 is compiled into `nvgt_midi.dll` itself, and the plugin's import table lists only
system DLLs. Copying it does nothing. If something else ever loads it, note that it needs
`sndfile.dll` and `SDL3.dll`, and NVGT does not ship `sndfile.dll`.

## Run the demo

```
cd plugin\nvgt_midi\demo
nvgt demo.nvgt
```

or with the two files named:

```
nvgt demo.nvgt ..\soundfonts\GeneralUser-GS.sf2 demo.mid
```

Three stages, each spoken and printed before it starts:

1. a live C major arpeggio through `note_on` and `note_off` on channel 1, piano
2. `demo.mid` played by the plugin's own player: piano melody, string chords, a bass line and a
   hi-hat, sixteen seconds
3. the same file again with the chord channel locked to a violin by `set_channel_override`. The
   file asks that channel for strings, so a violin in place of the strings is the override working.

If you heard all three, the plugin, the soundfont and the player all work.

## The parts of the API worth knowing first

```angelscript
#pragma plugin nvgt_midi

midi_synth@ synth = midi_synth();
int sf = synth.load_soundfont("sounds/gm.sf2");   // id >= 0, or -1
synth.attach_to_endpoint();                        // connect to the default audio output
synth.load_midi("music/theme.mid", true, true);    // autoplay, fresh player
while (synth.player_status != MIDI_PLAYER_DONE) wait(100);

synth.note_on(3, 60, 100);                         // live notes, channel, key, velocity
synth.note_off(3, 60);
synth.set_channel_override(3, 0, 40);              // keep channel 4 on the violin, whatever a file asks
```

The full API, with every method and its arguments, is in `docs/README.md` inside Sam's plugin zip.
Two things in there are easy to miss:

- The channel override is applied to **events coming from a MIDI file**, in the player's callback.
  A script that calls `program_change` on that channel still changes it. Set the override before
  `load_midi` and the file cannot move that channel off the instrument you chose.
- `filter_gm_reset_sysex` is on by default, so a file that embeds a GM System On SysEx will not
  reset your instruments mid-song.

## The soundfont, and why this one

The bank is **GeneralUser GS 2.0.3** by S. Christian Collins: 128 General MIDI programs at bank 0,
13 drum kits at bank 128, 920 samples, 32,319,396 bytes, SHA-256
`9575028c7a1f589f5770fccc8cff2734566af40cd26ed836944e9a5152688cfe`. It is the bank this demo uses
and the one worth starting a game with: it is small, it is a GM bank, and it is designed for exactly
this.

Its licence (in `soundfonts/LICENSE-GeneralUser-GS.txt`, quoted from the author's own file) says:

> You may use GeneralUser GS without restriction for your own music creation, private or commercial.
> This SoundFont bank is provided to the community free of charge. Please feel free to use it in
> your software projects, and to modify the SoundFont bank or its packaging to suit your needs.

It also says plainly that the author cannot be 100% certain where every sample in the bank came
from, that none of them came from commercial SoundFont packages or sample CDs, and that he has had
no complaint about sample ownership in the twenty-five years since he published it. If you plan to
sell a game, that paragraph is the one to read first, and it is the reason this is written out here
rather than left in a file nobody opens. His only other request is that you do not hotlink his
download files: ship your own copy, as this folder does.

Two obvious alternatives were rejected, both on facts rather than taste:

- **FluidR3Mono_GM** is the cleanest licence of the lot (MIT, Frank Wen and Michael Cowgill, 14 MB)
  but it is published as an **.sf3**, an Ogg-compressed bank, and the FluidSynth inside
  `nvgt_midi.dll` was built without libsndfile, which is what decodes Ogg. An .sf3 will not load
  here. The DLL says so itself: its strings include "Unsupported wave format %u (without
  libsndfile)", and it imports no sndfile DLL.
- **FluidR3_GM.sf2** is the same samples under the same MIT licence as an uncompressed .sf2, but it
  is 141 MB, which is a lot to put in a repository and a lot to hand someone with 15 GB of Drive.

## Licences

| Piece | Licence | What it means when you ship a game |
| --- | --- | --- |
| `nvgt_midi.dll` | zlib, Sam Tupy | Keep his notice with it. Commercial use is fine. |
| FluidSynth inside that DLL | LGPL-2.1 or later | The LGPL travels with the DLL, so ship the source or a relinkable form beside it. Sam's plugin zip has the full FluidSynth source and the SConscript to rebuild it. |
| `libfluidsynth-3.dll` | LGPL-2.1 or later | Same terms; it also needs `sndfile.dll` (LGPL-2.1) if anything loads it. |
| `GeneralUser-GS.sf2` | GeneralUser GS License v2.0 | Free to use in software, free to redistribute with the licence file, credit the author. |
| `demo.nvgt`, `demo.mid` | MIT, like this repository | Do what you like with them. |

The demo MIDI file was written for this repository with a small Python script rather than taken
from anywhere, so there is nothing to credit and nothing to check.

## What is unproven

- **Nobody has heard this on Windows.** The machine that prepared this folder has no audio device
  at all. What was checked: the bank parses as a valid SoundFont 2.01 file with all 128 GM programs
  at bank 0, 13 kits at bank 128, PCM samples and sample offsets that are all in range; `demo.nvgt`
  compiles with NVGT 0.90.0-dev against a stub of the plugin's registered API, and its file lookup
  and stage flow run; and the plugin's DLL was read for its imports and its build strings, which is
  where the "no libsndfile, FluidSynth 2.5.2 inside" finding comes from.
- **Not checked**: that the plugin loads under Windows NVGT, that the bank loads in this particular
  FluidSynth build, and that the three stages make the sounds they claim. Those need your machine
  and your ears, which is what the demo is for.
- The `.sf3` finding is from the DLL's own strings and import table. If you ever try an .sf3 and it
  loads, that finding is wrong and this paragraph should be corrected.
