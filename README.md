# nvgt-libs

Libraries for [NVGT](https://nvgt.dev), the Nonvisual Gaming Toolkit.

## CAEpy

The first one here is **CAEpy**, a small audio game framework that started life as
Python. This is the same framework in NVGT: one include per Python module, NVGT's own
sound, window and input where they already do the job, and a playable example so you
can hear it rather than only read it.

Nothing here needs Python, `fmod.dll` or `win32gui.pyd`. Drop `include/` next to your
script, `#include` what you need, and add `using namespace caepy;`.

## Building

`.github/workflows/build.yml` runs `tests/selftest.nvgt` and builds `examples/sound_maze` for Windows on every push to `main`, and attaches the example as `nvgt-libs-windows`, kept 14 days. It uses the dev NVGT, which is 0.90.0_dev, because the action's `latest` is 0.89.1_beta and too old for these modules.

## Online chat template

`templates/online_chat/` is the old BGT online chat template rebuilt on NVGT: the same shape (a name,
a menu, a connection, a two channel chat buffer, a message of the day, join and leave sounds, a
server information key) with NVGT's own network object, accounts with passwords checked by
SCRAM-SHA-256, and every packet after login encrypted and signed. It has its own README with what to
change to make it your game, and two headless tests: one against published crypto vectors, one that
runs a real server and real clients over 127.0.0.1.

## Credit

- The original CAEpy framework is **CK Marion's** work, ported here with his permission.
- The 2D/3D geometry and physics modules (`j2d`, `j3d`, `object`, `phys`, `group3d`,
  `imap`) are CAEpy's ports of **Carter Temm's** [bgt_includes](https://github.com/cartertemm/bgt_includes)
  collection, in particular the `bgrotation` set. The solidity constants and the
  form/group design come from there.
- `j3d.linePointIntersection` is credited inside the original archive to **"Bammer"**.
- `linedist` is **Sun's** Java `Line2D` maths, carried through the same chain.
- `nv_form` is **Ivan Soto's** library, carried here unmodified under his MIT licence (2025), with
  his documentation and his own test scripts.

The original CAEpy archive carried no licence file and no author name. CK Marion gave
permission for this port and for it to live here; the upstream BGT material was
published by its authors for the community. This repository is MIT licensed (see
LICENSE) with the credits above kept intact.

## What is in the box

```
include/            one .nvgt per CAEpy .py module, plus achievement, audioutils, cards,
                    collider,
                    dice, dlg_seens, door, downloader, dynamic_menu_item, dynamic_menu_pro,
                    events_and_parcers, grid_cursor, hip,
                    joystick_helpers,
                    game_map, game_object, hazard, map, music_system, nv_form/ (Ivan Soto's form
                    library, a directory of its own), platform_map, scoreboard, wall_tones,
                    weapons, weapons_simple and game_skeleton
examples/sound_maze/ a small playable game built on the framework
examples/game_skeleton/ the skeleton game, with its sounds
templates/online_chat/ a working online chat: server, client, accounts, encrypted packets
tests/              headless checks, one selftest per library
plugin/nvgt_midi/   Sam Tupy's MIDI plugin, with a shippable General MIDI soundfont and a demo
```

## Module map

| CAEpy (Python) | Here | What happened |
| --- | --- | --- |
| `vector.py` | `include/vector.nvgt` | Ported onto NVGT's native `vector` type: `nv()`, `vecstr()`, `vlen()`, `vnorm()`, `vpow()`, `fromstring()`. The class itself is gone because NVGT has one. |
| `linedist.py` | `include/linedist.nvgt` | Ported line for line. |
| `imap.py` | `include/imap.nvgt` | Ported, minus the 360-entry sin/cos/tan lookup tables. NVGT's trig is native; the tables were a BGT speed trick. `rotate`, `rotate3d`, `cross`, `dot`, `uvec`, `sum_angles`, `dif_angles`, `vectorhash` all kept. |
| `j2d.py` | `include/j2d.nvgt` | Ported: `rect`, `convex`, `circle`, `right_triangle`, `marmy`, `segs_intersect`, `triangle_contains`, `convex_contains`, `get_center`, `get_intersections`, `segs_intersection`, `toString`. |
| `j3d.py` | `include/j3d.nvgt` | Ported: `form` base, `box`, `sphere`, `cylinder`, `mesh`, `linePointIntersection`, `linePlaneIntersection`. **`cone` is not ported**: its own `intersects()` is marked unfinished in the original (`# No. Wrong.`, `# GAH!`) and nothing else in the archive uses it. |
| `object.py` | `include/object.nvgt` | Ported: `object`, the solidity constants, `new_object`, `default_movement`, the movement callback. |
| `phys.py` | `include/phys.nvgt` | Ported: `collide` (box/sphere/cylinder/mesh branches), `collide_bcy`, `collide_bm`, `segs_intersection3d`, `contains`. **Not ported**: `contact_spaces` and `sphere_points`, the voxel solidity helpers, and the cone branches that went with `cone`. |
| `group3d.py` | `include/group3d.nvgt` | Ported: `group3d` (add, move, translate, rotate, scale, bounds/envelope caching, contains, intersects), `new_group3d`, `get_center3d`. **Not ported**: the `heightfield`, `HNode` and `fobj` layers from the same file. |
| `FiniteStateMachine.py` | `include/FiniteStateMachine.nvgt` | Ported: the `FiniteStateMachine` interface and the `FSM` class with its counter, `step` and the four hooks. |
| `fsound.py` | `include/fsound.nvgt` | **Replaced by NVGT's native `sound`.** The `fsound` class stays as a thin wrapper with the BGT scales (volume in dB, pan -100..100, pitch in percent) so CAEpy-style code reads the same. `fmod.dll` is not used. |
| `fsound_positioning.py` | `include/fsound_positioning.nvgt` | Ported: `convert`, `position_sound_1d/2d/3d` and their `custom_` versions. The original's FMOD 3D-channel fast path is dropped; NVGT's `sound_pool` does real 3D positioning. |
| `fsound_pool.py` | `include/fsound_pool.nvgt` | **Replaced by NVGT's `include/sound_pool.nvgt`**, which is the same BGT design already used by the converted games. The module just includes it and lists the name mapping. |
| `game.py` | `include/game.nvgt` | Ported: fps, dt, frame, the `tick`/`repaint`/`key_pressed`/`key_released` hooks. pygame's window and event queue are replaced by `show_window`, `ticks` and `wait`; keys are polled from a list the game registers with `watch_key`. |
| `KeyC.py` | `include/KeyC.nvgt` | Ported: the eleven-button pad, its bit flags, press/release, the save string and `Arrows()`. Key codes are NVGT's `KEY_*` constants. |
| `keyconfig.py` | `include/keyconfig.nvgt` | Ported: named bindings, press/release, the text file format, `key_code_from_name`, `key_name_from_code`, `load_keyconfig`. |
| `JMenu.py` | `include/JMenu.nvgt` | Ported as it was: a menu model with items, values, selection and the sound-name hooks (`move`, `toggle`, `activate`, `error`). Speech is the caller's job. |
| `quickdict.py` | `include/quickdict.nvgt` | Ported onto an NVGT `dictionary`: `gets/getn/geti/getf/getd/getV/setV/aset/aexists`. |
| `pybes.py` | `include/pybes.nvgt` | Ported the parts NVGT does not already have: `string_to_number`, `string_left/right/trim_*`, `string_contains`, `string_split`, `string_replace`, `strandom`, `xor_bool`. `file_exists` and `directory_exists` are native. |
| `stdlib.py` | `include/stdlib.nvgt` | Ported: the BGM crossfade (`playsong`, `getBGM`, `updatebgm`, `crossfade`), the `bgmusic` class and the small helpers (`between`, `vecstr`, `format_for_filename`). **Not ported**: the hex/noise sample builders, which built WAV bytes by hand. |
| `multivarconv.bgt` | - | Not ported. It is a BGT source-formatting utility (split comma-separated variable declarations), not part of the framework. |
| `fmod.dll`, `win32gui.pyd` | - | Not needed. NVGT has its own audio and window. |

Everything lives in `namespace caepy`, so `using namespace caepy;` at the top of your
script. Names that NVGT already defines were renamed to avoid clashes:
`xor_bool` (the `^^` operator owns `xor`), `key_code_from_name` / `key_name_from_code`,
`is_number_string`, and `vector`/`vecstr` helpers.

## Where this port deliberately differs

These are bugs in the archive that would have made the port useless, so they are fixed
here and marked in the source:

- `group3d.get_bounds()` stored half-extents, so a group's own `contains()` rejected its
  children. It stores full extents now.
- `object.default_movement()` returned the moved form and left the object where it was,
  so a callback that ignored the return value never moved anything. It stores the
  result on the object now.
- `keyconfig.load()` split on `\n` after turning `\r` into `\n`, which left a blank line
  after every entry, and then read from the wrong offset; the first binding came back
  empty. It now normalises line endings, drops blank lines and reads from after the
  count.

## cards

Playing card classes for card games: a standard 52-card deck with suits, ranks and values,
in two enums and three classes.

- `enum suit` (clubs, diamonds, hearts, spades) and `enum rank` (ace through king).
- `card`: suit and rank, `suit_name`, `rank_name`, `short_suit` and `short_rank` for
  speaking it, `is_red`, `is_black`, `is_face_card`, `is_ace`, `face_value`, a
  `blackjack_value` (10 for a face card, 11 for an ace, its own number otherwise),
  `to_string` and `to_short_string`, and `==` and `<` so cards compare and sort.
- `deck`: a full 52-card deck when it is made; `reset`, `shuffle` (Fisher-Yates), `deal`,
  `peek`, `deal_hand`, `has_cards`, `cards_remaining`, `total_cards`, `add_card`,
  `remove_card`, `clear`, `get_card` and `to_string`.
- `hand`: `add_card`, `remove_card` by card or by index, `clear`, `empty`, `get_card`,
  `has_card`, `has_suit`, `has_rank`, a `blackjack_value` that counts an ace as 1 when 11
  would bust the hand, `is_blackjack`, `is_bust`, `sort_by_rank`, `sort_by_suit`, and
  `to_string` / `to_short_string`.

`deal()` and `peek()` hand back a handle to the card inside the deck (`card@`), and null
once the deck is empty, so copy the card out if you need it to outlive the deck.

```
#include "cards.nvgt"

void main() {
	deck d;
	d.shuffle();
	hand h;
	h.add_card(d.deal());
	h.add_card(d.deal());
	print(h.to_string() + ", " + h.blackjack_value + " points");
}
```

`tests/cards_selftest.nvgt` checks the deck, the card values and the ace rule, and runs in
CI with the other selftests.

The module is Soham Mondal's, written in 2025; see `CREDITS.md`. One thing its own header
overstates: it says the classes are useful for games like Uno, but this is a standard
52-card deck with four suits and thirteen ranks, and Uno needs its own card type with
colours and action cards. The header's list is what the deck can be used to play, not what
is implemented here.

## collider

Grid colliders for a tile-based game: rectangles on the map that a player can bump into.

- `collider`: a rectangle (`minx`, `maxx`, `miny`, `maxy`) with an `interact_text` and a
  `contains(x, y)` test.
- `colliders`: the list of them, with `add_collider` (returns the new index),
  `spawn_collider` (makes one and adds it), `clear_colliders`, and `collider_index_at(x, y)`
  for the collider covering a tile, or -1.
- `bump_collider(x, y, pool, sound)`: reports a bump on the collider at a tile. It sets
  `last_collider_index` and returns true when there is one, false when there is not. The
  sound is the caller's: pass your own `sound_pool` and your own path and it plays one shot
  through that pool. Pass nothing, a null pool, or an empty path and the bump is still
  reported, silently.
- `can_interact(idx, x, y)`: true when the position is exactly one step (four-way) from that
  collider, for a bump or a press-to-interact.
- `clamp_i(value, min, max)`: a small helper the interaction check uses.

The library has no global sound pool and no sound files of its own. It needs only the
`sound_pool.nvgt` that ships with NVGT.

```
#include "collider.nvgt"

void main() {
	sound_pool p;
	spawn_collider(2, 4, 2, 4, "a wall");
	if (bump_collider(3, 3, p, "sounds/bump.ogg"))
		print("you bump into " + colliders[last_collider_index].interact_text);
}
```

`tests/collider_selftest.nvgt` checks it with a pool that records instead of playing, so it
runs headless in CI with the other selftests.

## game_object

Objects on the map that keep a sound at their centre and say something when the player
interacts with them: chests, signs, machines, anything a player finds by ear and uses.

It is the collider module with two things added, so a game_object is a collider and everything
that already works with colliders works with these.

- `game_object`: a `collider` with an `objsound`, the centre of its rectangle (`sx`, `sy`,
  `sz`), and the `sound_slot` its looping sound plays in.
- `object_host`: what the library asks the game for. Subclass it and override the parts you
  have: `pool()` for the `sound_pool` the object sounds play in, `player_x()`, `player_y()`,
  `player_z()` for the listener, and `speak_text(text)` for speech. Every one of them has a
  safe default (no pool, the origin, silence), so a host that overrides nothing works and says
  nothing, and a game with no pool or no speech still interacts without throwing.
- `spawn_object(host, minx, maxx, miny, maxy, text, sound)`: makes the object, adds it as a
  collider, starts its looping sound at the centre of the rectangle and keeps the handle in
  `objects` at the same index as the collider. An empty sound name makes a silent object.
- `interact_last_collider(host, x, y)`: speaks what the player is standing next to, and returns
  false when the last collider bumped is not exactly one step from that position. Call it with
  the tile the player is on, after `bump_collider` has recorded the bump.
- `destroy_all_objects(host)`: stops the objects' own sounds and forgets them. The colliders
  stay, because they are the level's geometry; a collider whose object is gone speaks its own
  `interact_text`, so a level that is torn down does not go silent or throw.
- `objects`: the list of objects, kept in step with `colliders` by index.

**One object's sound is paused while it speaks, not the whole pool.** The reason to hold the
sound at all is so the beacon does not talk over the text. Pausing the pool would stop the
game's music, footsteps and every other beacon for as long as every interaction lasts, which is
a side effect nobody asked for. If a game does want everything quiet, it can pause the pool
inside its own `speak_text`.

```
#include "collider.nvgt"
#include "game_object.nvgt"

class my_host : object_host {
	sound_pool p;
	sound_pool@ pool() { return p; }
	double player_x() { return px; }
	double player_y() { return py; }
	void speak_text(const string&in text) { /* your speech call here */ }
	double px = 0;
	double py = 0;
}

void main() {
	my_host host;
	spawn_object(host, 2, 4, 2, 4, "a chest", "sounds/chest.ogg");
	// the player walks into the chest at (3, 3), then presses interact
	bump_collider(3, 3);
	interact_last_collider(host, 3, 2);
}
```

Include `collider.nvgt` first and then `game_object.nvgt`. NVGT has no include guard, so
this module does not include the collider one for you: a game that already includes it would
otherwise get every collider name twice. The `sound_pool.nvgt` that ships with NVGT is included
here.

The module is `game_object.nvgt` because `include/object.nvgt` is already the CAEpy world
object, which is a different thing. The names inside are the ones it came with.

`tests/game_object_selftest.nvgt` checks it with a pool and a host that record instead of
playing and speaking, so it runs headless in CI: spawning, the sound landing at the centre of
the rectangle, the listener being the player, interaction speaking once with only its own sound
held and in the right order, a silent object, a textless object, the fallback to a plain
collider's text, a missing object entry, destroying everything, and a host with no pool or no
speaker still interacting without throwing.

## dlg_seens

The accessible dialog layer: speak a message and wait for the reader, and show a message of
several lines one line at a time.

- `dlg(message, timeout=-1)` speaks it and waits. `c` copies it to the clipboard, any arrow
  hears it again, enter or `a` dismisses it, and a timeout of 0 or more ends the wait on its
  own.
- `mdlg(messages)` shows a multi-line message: open, scroll and close sounds if a sound hook
  is wired, enter moves to the next line and closes on the last one, and left and right (or
  up and down) move back and forward between lines, so a line that went by too fast can be
  heard again. `c` copies the line being shown.
- `dlgplay(file, enableenter=true, fade=false, fadetime=40)` plays a sound and lets enter (or
  `a`) skip it, fading out over `fadetime` milliseconds per step when `fade` is on.

Nothing has to be provided by the host script: speech is `screen_reader_speak` and the
clipboard is `clipboard_set_text`, both built into NVGT. Two hooks change that: `dlg_say`
(how a line is spoken) and `dlg_sound` (how a dialog sound is played). Both are function
handles, so a host wires its own in one line:

```
#include "dlg_seens.nvgt"

sound_pool p;

void my_dlg_sound(const string&in file) {
	p.play_stationary(file, false);
}

void main() {
	@dlg_sound = @my_dlg_sound;
	dlg("Saved. Press c to copy this message.");
	mdlg("Line one\r\nLine two\r\nLine three");
}
```

Without a `dlg_sound` the dialogs are silent, and the sound names are never opened:
`sounds/dlg/copy.ogg`, `open.ogg`, `scroll.ogg` and `close.ogg`.

What changed from the original:

- A message was split on `\r\n` only, so one written with plain newlines came out as a
  single line with the open, scroll and close sounds around it. It splits on `\r\n`, `\n`
  and `\r` now, and drops empty lines, which have nothing to say.
- `mdlg` was forward only, each line a fresh `dlg`, so a line that went past could not be
  heard again. The line being shown lives in `dlg_lines` and left and right move between
  lines; `dlg`'s own speaking and copying are used rather than nesting `dlg` calls.
- It used a global `p` and a global `speak` that it never declared, so it could not compile on
  its own and the error pointed at this file rather than at the missing piece. It needs
  nothing from the host now, and the two hooks above are optional.
- It spoke "Copied" before calling the clipboard. It copies first and says "Copied" or
  "Could not copy" from the result, so a failure is not reported as a success.
- `a` to advance was tested with `key_down`, which is true for as long as the key is held, so
  holding `a` through consecutive dialogs skipped several at once. It is `key_pressed` now,
  which is true only on the press, and the same goes for skipping a sound in `dlgplay`.

`tests/dlg_seens_selftest.nvgt` covers what runs headless: splitting on every newline form,
and the walk through a message in both directions. Speech, key handling and sound playback
are not covered and cannot be here: there is no audio device, no screen reader in CI, and
nothing presses keys.

## downloader

Download a file to disk with spoken progress, the way a blind user needs it: the percentage and
the sizes on demand, beeps that rise with progress, and escape to cancel.

Nothing beyond the engine and a speaker is needed. The transfer is NVGT's own `http` class, the
beeps come from `tone_synth`, and speech is `speech.nvgt`'s `speak`. The earlier version of this
module needed the nvgt_curl plugin and audioutils; that dependency is gone.

- `download_file(url, filename, quiet=false, msg=..., s=false)` runs the download and returns what
  happened: `"finished"`, `"canceled"`, `"redirect"`, `"no_response"` or `"request_error"`.
- Keys while it runs: space speaks the percentage and the sizes, `1` the file size, `2` how much
  is downloaded, `3` how much is left, `m` mutes or unmutes the beeps, `h` repeats the help,
  escape cancels.
- `readable_size(bytes, precision=2)`: `"1.5 MB"`, `"1024 KB"`, `"0 B"`.
- `set_speech_interrupt(flag)`: sets the default interrupt flag for the speech this module makes.

```
#include "downloader.nvgt"

void main() {
	show_window("Example downloader");
	string status = download_file("https://example.com/thing.zip", "thing.zip");
	if (status != "finished" and file_exists("thing.zip"))
		file_delete("thing.zip");
}
```

**The status codes.** `2xx` is a finished download. `3xx` is `"redirect"`: the http class hands
back the redirect rather than following it, so the request ended without the file. That is not a
success and it is not the server's fault either, so it gets its own status instead of being
lumped in with a failure. `0`, which is what a refused connection or a name that does not resolve
gives, is `"no_response"`. Anything else, including a 1xx, is `"request_error"`.

**Two limits, deliberately not fixed blind:**

- **The whole body is held in memory** and written to disk once at the end, so the memory cost is
  the file's size. That is fine for the sizes this is used for and would need streaming for a
  large file.
- **Every size readout comes from `response_headers.content_length`.** A chunked response with no
  content length reports zero bytes, so the sizes read `0 B` and the percentage has nothing to
  work from. That is the header being absent, not the progress code being broken.
- One download at a time: the http object, the status and the two synths are globals, as he wrote
  them.

What changed from his version: escape set `"canceled"` and then returned an empty string, so a
caller never saw the cancellation and his own example's cleanup never ran, leaving the partial
file on disk; it returns the status now. `check_status` treated every code of 300 or more as an
error, which would have called a redirect a failure; the mapping is a pure function,
`status_for_code`, with its own `"redirect"` status. The completion line was spoken without the
interrupt flag, so it always cut the speaker off even when the caller asked for quiet; it uses
the caller's flag throughout. `download_status` is global, so a second call inherited whatever
the first left; it is cleared at the top. `check_status` also took the speech-interrupt flag as
its "be quiet" flag, so asking for interruptible speech silenced the error too; the two are
separate arguments now. And `readable_size` took a `float`, which cannot tell one byte from the
next above about 16 MB and reports a byte short of a gigabyte as exactly a gigabyte; it takes a
`double` now.

`tests/downloader_selftest.nvgt` covers `readable_size` across every unit and at the boundaries
between them, and the whole status mapping. It cannot cover a real download, the keys, the speech
or the beeps: a real download needs a network and a server, and creating a sound needs an audio
device. The http class is never given a URL in the test, which is why the status mapping is a
pure function.

## dynamic_menu_pro

The speech menu that BGT audio games pass around: `m_pro.nvgt`, version 2.8, a class called
`dynamic_menu_pro`. It travels inside the games that use it, one copy per game, each one slightly
different. The file names no author, so none is credited here; it is the BGT era's community work.

What it is: a list of items, arrow keys, letters and numbers to move around it, speech and optional
click, edge, wrap and enter sounds, optional menu music, and a callback per item. A game builds the
list, sets a few flags, and calls `run_extended()`.

Two files, and that is on purpose. `dynamic_menu_item.nvgt` holds the item class and the
`menu_callback` funcdef, because that is how the original travelled: the games that carry this menu
keep the item class in a file of its own and declare the callback in their entry script. A game that
has neither gets both from here, and `dynamic_menu_pro.nvgt` includes the item module by name, so a
game that already has one keeps its own.

The item class comes in three shapes in the games that carry it: `option`, `is_filename` and `name`
alone; those plus `letter`; and those plus both `letter` and `activate`. The module reads none of the
extra fields. The letter and the flag whether choosing an item fires it straight away are kept in the
menu's own `item_letter` and `item_activate` arrays, because a module that read them from the item
could not compile against a host whose class lacks them, and most of the collection is in one of the
older shapes. A host that sets those fields itself would be ignored; nothing in the collection does,
since the only code that ever touched them is the menu copies this replaces.

`include/dynamic_menu_item.nvgt` is the smallest shape and `tests/shapes/full_item` is the largest,
and CI runs the same selftest against both, so the behaviour is proven with and without the fields.

**One speech call instead of five.** The original kept five screen reader objects and picked one at
runtime. NVGT has a single `screen_reader_speak(text, interrupt)` that goes wherever the player's
reader is, so the index machinery is gone rather than renamed. `speech_output` keeps its meaning for
callers: `0` is the synthesiser, anything above `0` is the screen reader. The synthesiser is a
`tts_voice`, a type the engine has without any include, so this module pulls no speech layer in. That
matters for the games it came from: 95 of them define their own `speak()`, and a module that included
`speech.nvgt` would collide with every one of those. `force_sapi` still takes the synthesiser even
when the reader is the chosen output.

**The loop pumps input at the top.** NVGT only updates key state while a script yields, and every
key branch in this loop continues before the loop's own `wait()`. A wait at the bottom is therefore
skipped by exactly the branches that need it: arrows are seen only by luck and Enter never returns a
choice. In the family of copies this module replaces, that wait sat at the bottom in 195 of 201
folders. It is the first statement of the loop here.

**The fade is something the menu ticks.** The original faded music by sleeping inside the fade, so a
menu could freeze while it faded. `menu_fade` steps one volume change per loop pass, and `update()`
returns false once it is done.

**Music is made when it is first added.** Constructing a `sound` aborts the process on a machine with
no audio device, and the original made one as a class member, so a menu could not even be created
there. `music` is now created in `add_music()`. That is what lets the selftest below exist.

**The bugs that were fixed**, all marked in the source:

- Three sound guards were inverted: `if(can_play(x)) return;` meant a sound played only when it was
  missing. A sound now plays when it has a name *and* the file is there.
- `convert_to_pan` divided by `length - 1`, so a one item menu divided by zero, and a `try`/`catch`
  around the call hid it. One item now sits in the middle of the range, and the first of many is the
  low end, which is what a pan spread is for.
- `add_item_extended` took `filename[0]` as the item's key, which indexes an empty string when the
  item has no filename. The letter now comes from the item's text, lowercased, and is empty when
  there is no text.
- `speak_position_information` was ignored on the screen reader path: both branches of that `if`
  spoke the same thing. It is honoured now.
- The intro's guard was inverted (`if(start_position < 1 && auto_speak_first)` returned an error), so
  asking to speak the first item with the default start position always failed.
- `reset(true)` left flags behind: `enter_sound` and `wrap_sound` were never cleared, and neither
  were `enable_numbers`, `enable_side_scrolling` and `enable_multi_letter_navigation`. A second menu
  inherited the first one's.

The class surface is the original's, name for name and arity for arity, including both forms of `run()`
the family uses (with and without a starting position), with `get_item_letter(item)`
added because the selftest needs to read what first letter navigation will match, and because a game
announcing a key needs it too. The fields are public as they were, including `menu_position`, which
games read from their own code while a menu is up.

Everything outside the class carries a `dmp_` prefix: `dmp_convert_to_pan`, `dmp_lower`, `dmp_left`,
`dmp_is_digits`, `dmp_fn` and `dmp_translate`. The original called two functions the host game was
expected to define, `translate()` for item text and `fn()` for sound paths. A module cannot expect a
host to define them and cannot define them itself without colliding with a host that does, so they
are hooks here: `menu_text_hook` and `menu_sound_hook`, empty until a game sets one. The same prefix
keeps `dmp_convert_to_pan` out of the way of a game that has its own `convert_to_pan`, which one of
the folders in the collection does.

Menu sounds and music load from the filesystem, as they did in the copies this replaces: no pack
file is passed to `load()`.

```nvgt
#include "dynamic_menu_pro.nvgt"

dynamic_menu_pro menu;
menu.add_item_tts("Start game");
menu.add_item_tts("Options");
menu.add_item_tts("Quit");
menu.enable_first_letter_navigation = true;
menu.wrap = true;
int choice = menu.run_extended("Main menu", true, 1, true);
```

`tests/dynamic_menu_pro_selftest.nvgt` runs 51 checks and needs no window, no key press and no audio
device: the item list and its names, the letter from a filename, from text, from a given key and
from no text at all, the activate flag and the letter round trip through the menu's own arrays, `reset(true)`
clearing the sounds and the three flags it used to leave, a partial reset keeping the settings, the pan mapping at one item and at five, the sound guard on an
empty name, a missing file and a file that is there, an inert fader, and the speech mode and hook
setters, and a menu of spoken items starting and stopping on a machine with no audio device at all.
What it cannot check is the menu loop's key handling, which needs keys, and any actual speech or sound,
which needs a device.

## events_and_parcers

An event system with a text-format script parser, for RPG-style games: named events in a file, each
with actions and an optional condition.

```
// a comment
event:arrive_village:result:text:You arrive in the village.
if gold>=5
text:You can afford a room.
wait:500
```

- `load_events(filename)`: reads the file. `event:<name>:result:<action>` starts an event and the
  lines after it are its further actions.
- Actions: `text:<message>` speaks it, `wait:<milliseconds>`, `plsound:1:<name>` plays
  `sounds/<name>.ogg` in place, `plsound:2:<name>:<x>:<y>` plays it at a position (the listener is
  `event_listener_x` / `event_listener_y`, which a game sets as the player moves), and
  `if <variable><op><number>` gates everything after it with `=`, `==`, `!=`, `>`, `<`, `>=`, `<=`.
- `trigger_event(name)` returns true when the event ran. An event is consumed only when it ran, so
  one whose condition was false can fire later once the condition holds.
- `set_variable`, `get_variable`, `has_variable`, `clear_variables`: the variables the conditions
  read.
- `reset_event(name)` and `reset_events()`: re-arm. Without them every event was single-use for the
  life of the process, with nothing saying so.
- `event_triggered(name)`, `event_count()`.
- `parse_number(text, result)`, `parse_if_condition(line)`: the parser on its own.

Speech goes through the `event_say` hook, which defaults to `screen_reader_speak`, so a host with
its own dialog layer or speak function wires it in one line: `@event_say = @my_say;`. It needs
NVGT's own `sound_pool.nvgt` and `speech.nvgt`, which it includes.

What changed from the copy that arrived, and why the original could not build:

- `register_variables()` set `gold`, `level` and `xp`, none of which the file declared. Those are an
  RPG's variables, not a library's, so there is `set_variable(name, value)` and the host registers
  its own.
- `event@[] events(0);` sat above the `class event` it needs. The class comes first now.
- It used `.trim()`, `.begins_with()`, `.insertLast()`, `string_split` and `file.reached_end`, and
  included `dlg.nvgt`. None of those exist in this NVGT build: the names here are
  `trim_whitespace`, `starts_with`, `insert_last`, `split` and `file.eof`, and there is no
  `dlg.nvgt` in the includes, so the text action speaks through the hook instead.
- `parse_if_condition` took the first `=` and nothing else, so `gold>=5` read a variable called
  `gold>`, only equality could be tested, and a malformed condition returned true. It finds the
  operator first, handles all six, and a condition it cannot understand is logged and fails rather
  than running the block.
- `parse_double` answers 0 for text, so `if gold=abc` compared against zero. `parse_number` says
  whether the text was a number, and a bad value fails the condition.
- An event whose condition failed was marked triggered anyway, so it could never fire later. It is
  consumed only when it ran.
- `read_until("\r\n", true)` split only CRLF, so a file with plain LF endings read as one line. It
  reads with `read_line`, which takes both, and the loop cannot fail to advance, which the old
  inner loop could on a trailing blank line.
- `play_stationary_sound` and `play_2d_sound` built a `sound_pool_item` by hand, added it to the
  pool and never freed it, so every sound leaked an item. They use the pool's own calls, which own
  what they make.
- There was no way to reset `triggered`. `reset_event` and `reset_events` do that now.

`tests/events_and_parcers_selftest.nvgt` covers the number parser, every operator, malformed and
unknown-variable conditions, loading a file with both line endings, the action list each event gets,
the rule that a failed condition does not consume the event, and re-arming. It does not cover
sound: a `plsound` action needs an audio device this machine does not have, so no test file here
has one, and the text actions are captured through the hook rather than spoken.

## grid_cursor

A cursor that moves around a grid of rows and columns, for a blind player. The whole skill in a grid
game is knowing where you are and where the edge is, so it says both: the position on every move,
and which edge refused a move that could not be made.

- `grid_cursor(rows, columns)`: starts at row 1, column 1. A grid of 0 or less is held to 1 by 1,
  because a grid with no position has nothing to stand on.
- `move(direction)` with `UP`, `DOWN`, `LEFT`, `RIGHT`: true when the cursor moved, false when the
  edge refused it, and `hit_edge` holds the same answer afterwards.
- `position_text()`: "Row 2, column 3". `edge_text()`: "Top edge", "Left edge", and the four corners
  by name. `announce()` speaks one or the other, so a refused move is not the same sound as standing
  still.
- `set_position(row, column)` holds the position inside the grid; `reset()` returns to the start.
- Speech goes through the `grid_say` hook, which defaults to `screen_reader_speak`. A host with its
  own speak function wires it in one line: `@grid_say = @my_say;`.

`examples/grid_cursor/grid_cursor_demo.nvgt` is the demo: arrows move, enter says what is selected,
escape quits.

This is not `map.nvgt`: that is a one-dimensional surface with tile types and footstep sounds, and
`cards.nvgt` is card games. Neither has a cursor that walks rows and columns, which is what this is
for.

`tests/grid_cursor_selftest.nvgt` covers the starting position, movement in all four directions,
every edge and corner, a refused move that lands on an edge not being reported as one, holding a set
position inside the grid, a grid with no size, and reset. It needs no window, no key press and no
audio device.

## hip: the Helpful Includes Pack

Colton Hill's pack of small helpers, written in BGT, ported to NVGT. He asks for no credit because
they are simple functions; they are still his, so this is his work and the Credit section says so.

What is here: `percent`, `get_current_directory`, `dict_to_ini`, `ini_to_dict`, `average`,
`dget_double`, `dget_string`, `dget_sd`, `array_add_string`, `array_add_double`. The names and the
shapes are his.

**Not ported, because NVGT already has them:** `file_get_contents`, `file_put_contents` and the
`FILE_WRITE` and `FILE_APPEND` constants that went with them. Both functions are engine built-ins
in this build, so his wrappers only added a layer. The string helpers his code leaned on
(`string_split`, `string_replace`, `string_contains`, `string_left`, `string_to_number`) are built
in too, as `split`, `replace`, `find`, `substr` and `parse_double`.

**Not ported, because it is already in this repository:** `beep_percentage`. The downloader ships
its own `include/beep_percentage.nvgt`, and `audioutils` covers the tone work. His version also held
a global `sound` handle, which is the thing that cannot be created on a machine with no audio
device.

Bugs fixed, each marked in the source:

- `ini_to_dict` dropped the last key. Its second loop ran while the index was under a bound taken
  from the last index rather than the count.
- `ini_to_dict` removed comment lines while counting forward, so every removal also skipped the line
  after it, and its `continue` was outside the `if`, so it skipped every line it did not remove.
- `ini_to_dict` split on `\r\n` only, so a file written with plain newlines read as one line. It
  reads both endings now.
- `dict_to_ini` and `ini_to_dict` took the dictionary by value, which copied the whole dictionary on
  every call. They take a handle.
- `average` divided by the length without checking it; an empty array returns 0.
- `percent` divided straight through; a second value of 0 returns 0 instead of an infinite result.
- `array_add_string` and `array_add_double` compared the index against `length() - 1` on an unsigned
  value, so an empty first array wrapped that bound round and the index was taken as inside the
  array. Appending to an empty array works now.
- `file_get_contents` ignored whether the open succeeded, so a missing file returned an empty string
  with no way to tell it from an empty file. That one is the engine's now, and the engine's version
  reports the open.

`tests/hip_selftest.nvgt` covers 29 checks: percentages including a zero divisor, averages including
an empty array and a whole-number round, the directory of the running script, a dictionary round
trip through a file including a key with an empty value, comment and blank lines, plain newlines,
the last line not being dropped, a missing file, and inserting arrays at the end, in the middle, into
an empty array and past the end. It needs no window, no key press and no audio device.

## joystick_helpers

Gamepad support for a blind player: named rumble patterns, a recorder that captures a button combo,
an ini-backed action map so a player can rebind, and direction helpers for both sticks and the
triggers.

- `rumble_preset(name, low, high, duration, use_triggers, left, right)` and `rumble_manager`:
  add, get, remove and play by name. A preset only fires on a controller that reports it can
  vibrate, and only uses trigger vibration on one that reports it can do that.
- `js_recorder`: call `begin()`, then `update()` every frame. It takes the first set of buttons it
  sees held and keeps collecting until everything is released. `buttons`, `is_recording` and
  `has_captured` report what it found.
- `js_action` and `js_manager`: named actions with a button combo, saved as `name=Button+Button`
  lines in a text file. `update()` once a frame, then `action_is_down(name)` or
  `action_is_pressed(name)`.
- `joy_left`, `joy_right`, `joy_up`, `joy_down`, `joy_z_positive`, `joy_z_negative`,
  `joy_right_left`, `joy_right_right`, `joy_right_up`, `joy_right_down`,
  `joy_left_trigger_down`, `joy_right_trigger_down`: true while a direction is held, with a
  deadzone.
- `normalize_axis_unsigned`, `normalize_trigger`, `apply_deadzone`: the pieces, if you want them on
  their own.
- `js_button_to_string` and `string_to_js_button`, over `BUTTON_NAMES`.

**The axis range, checked in the engine source rather than assumed.** `joystick.x`, `y`, `z`, `r_x`
and `r_y` are the SDL axis value plus 32768, so they run 0 to 65535 with the centre at 32768
(`src/input.cpp`, `joystick::get_x()` and the ones beside it), and `slider_1` and `slider_2` are the
SDL trigger value doubled, so a trigger rests at 0. That is why the stick normalisation subtracts
32768: it is right for this build, and the direction helpers are not inverted. Two things follow
from it, and both are handled here: a stick that is not there reports 0 on every axis, which would
normalise to -1 and read as hard left, so every helper refuses a null or inactive stick; and a
trigger at rest would normalise to -1 under the stick formula, so triggers get their own 0 to 1
normalisation where a threshold means how far it is pulled.

`z` is the right stick's vertical axis in this engine, for BGT compatibility, so `joy_z_positive`
and `joy_right_up` read the same axis. Use one or the other.

The button indices in `BUTTON_NAMES` were checked against this build's own `joystick_control_type`
enum: A 0, B 1, X 2, Y 3, Back 4, Guide 5, Start 6, left stick 7, right stick 8, left shoulder 9,
right shoulder 10, dpad up 11, down 12, left 13, right 14, misc 15, paddles 16 to 19, touchpad 20.
The triggers are axes here, not buttons, so they get the two indices after the last real button,
21 and 22, which is what the recorder and the action map use for them.

Bugs fixed, each marked in the source:

- Both `js_recorder::update` and `js_manager::update` checked the triggers with an else-if, so with
  both triggers held only the left one was ever recorded or seen. Both are read now.
- `js_recorder` polled the keyboard for Escape, which took Escape away from the game it was running
  in. It polls no key by default: set `cancel_key` to a key code to enable that, or call `cancel()`.
- `save()` wrote through the file handle without checking it, so an unwritable path crashed instead
  of returning false. It returns false now.
- `remove_action` held `find()`'s result, which is -1 on a miss, in an unsigned value, so its guard
  was always true. Signed now.
- `load()` split on CRLF only, so a config written with plain newlines read as one line.
- `deserialize` split the whole line on every `=` and read only the second piece. It splits at the
  first one, and trims each button name, so a whole saved line with its CRLF reads back without
  losing the last button.
- `add_action` had two overloads, `(name, description, int = 0)` and `(name, description, int[]@ =
  {})`, which made a two-argument call match both and fail to compile. There are now two that
  cannot be confused: `add_action(name, description = "", buttons = {})` and
  `add_action(name, button)`.
- `_buttons_pressed` was assigned every frame and never read. Gone.
- `apply_deadzone` zeroed everything inside the deadzone and then returned the raw value outside
  it, so an axis jumped from 0 straight to 0.2 and lost a fifth of its travel. It rescales now, so
  the usable range is the whole range.
- `config_filename` defaulted to a path relative to the working directory. `default_config_path(company,
  product)` gives a per-user path instead; pass it to the constructor.
- Action names may not contain `=` or `+`, because those are the separators in the saved file.
  `add_action` refuses such a name instead of writing it out broken.

**No author is named anywhere in the original file**, so there is nobody to credit here; the names,
shapes and design are the original's.

`tests/joystick_helpers_selftest.nvgt` covers 85 checks and needs no controller: the axis and
trigger ranges, the deadzone rescale at its edges, the button name table and its round trips, an
action saving and reading back including a whole CRLF line, the manager refusing duplicates and
names with separators, a save and load round trip through a file, a file with plain newlines, an
unwritable path returning false, a missing file, removing an action twice, the recorder refusing to
start without a controller, rumble presets including a null preset and a null controller, and the
per-user config path. The machine it was checked on has no gamepad, which is also the case the
helpers have to survive: an inactive stick reports 0 on every axis, and the test checks that every
direction helper refuses it rather than reporting hard left.

## dice

A dice system for dice-based games: one die, and a tray of dice kept in a hand and a cup,
with rolling, modifiers, locks, sound and saving.

- `die`: `sides`, `value`, `modifier`, `locked` and `type`, and `roll()`. A roll is
  `random(1, sides) + modifier` and never goes below 1. A locked die hands back its value
  without rolling. `to_string()` reads `d6+2 (5)`, with `[LOCKED]` on a locked die.
- `dice`: the tray. `hand_dice` and `cup_dice` are its two lists of `die@`.
  - Adding and removing: `add_cup_dice(count, sides, type)`, `remove_cup_dice(index)` (-1
    takes the last), `clear_cup_dice`, and `move_dice_to_hand(index)` /
    `move_dice_to_cup(index)`, which move the same die between the two lists.
  - Modifiers: `add_dice_modifier`, `set_dice_modifier` and `remove_dice_modifier`, each
    taking `to_hand` and an optional `dice_index`, where -1 means every die in that list.
  - Locks: `lock_dice` and `unlock_dice`, with the same two arguments.
  - Rolling: `roll_hand_dice`, `roll_cup_dice` and `roll_all_dice`, which return the values
    they rolled, and `shake_hand_dice(times)` / `shake_cup_dice(times)`, which roll with a
    shake sound and a 200 ms pause between shakes.
  - Reading: `read_hand_dice_values`, `read_cup_dice_values`, `read_dice_summary`,
    `get_hand_total`, `get_cup_total`, `get_total`, and `get_hand_dice_count()` /
    `get_cup_dice_count()`. Read those last two with the brackets: they are written with the
    `property` keyword, which has no effect in this NVGT build.
  - Saving: `save_dice_tray(path)` and `load_dice_tray(path)` round trip every field of every
    die, a type with a comma in it included. Keep semicolons out of a type, since the save file
    uses them between dice.
  - Exporting and importing: `export_dice_tray(path)` writes the tray as a text file and
    `import_dice_tray(path)` reads it back into the same dice: same sides, modifier, value,
    lock, type and list. Each die is one line of
    `location:sides:modifier:value:locked:type`, with a readable line above it, and every line
    starting with # is skipped on import. The older short form, `hand:6:2:standard`, still
    imports, and a line it does not recognise is skipped rather than guessed at.
- Sound: the tray takes a `sound_pool` in its constructor and a pack through
  `set_sound_pack` (a `pack_interface` handle in this build), and plays six sounds, named
  `dice_roll.wav`, `dice_shake.wav`, `dice_add.wav`, `dice_remove.wav`, `dice_lock.wav` and
  `dice_unlock.wav` by default. Point `roll_sound`, `shake_sound`, `add_dice_sound`,
  `remove_dice_sound`, `lock_dice_sound` or `unlock_dice_sound` at other names to change
  them. With no pool, or with a name set to "", nothing plays and everything else still works.

Adding dice: `add_cup_dice(3)` is one three-sided die, `add_cup_dice(3, 6)` is three six-sided
dice, and `add_cup_dice(3, "d8")` is one three-sided die typed d8.

It depends on the `sound_pool.nvgt` that ships with NVGT, and nothing else.

```
#include "dice.nvgt"

void main() {
	sound_pool p;
	dice tray(p);
	tray.add_cup_dice(4);      // one four-sided die
	tray.add_cup_dice(3, 6);   // three six-sided dice
	tray.move_dice_to_hand(0);
	tray.lock_dice(true, 0);
	array<int>@ rolled = tray.roll_all_dice();
	print(tray.read_dice_summary());
	print("total " + tray.get_total());
}
```

`tests/dice_selftest.nvgt` checks the die, the tray, the modifiers, the locks, the save and
load round trip, the export and import round trip, the lines it skips and the sound names,
with a pool that records instead of playing. It runs headless in CI with the other selftests
and writes a few small files beside itself.

## door

Travel points: rectangles on a map that move the player to another map at a coordinate, as
soon as they walk in when the point is automatic, or on shift plus enter when it is manual.
Each point keeps a looping sound positioned over the rectangle with a range, plays an opening
sound when it is used, and a locked point refuses to travel and can put a collider in the way
that says why.

The library does not know your game. Everything it needs arrives through a `travel_host` that
you subclass against your own globals:

- `travel_pool()` and `open_pool()`: the `sound_pool` the looping travel sounds and the opening
  sound play in. They can be the same pool. With null pools the points are silent.
- `player_x()`, `player_y()` and `set_player_position(x, y)`: where the player is and how to
  move them.
- `load_map(destmap)`: load the destination map.
- `after_travel()`: everything after the map loads, such as resetting the zone and updating the
  world.
- `spawn_locked_collider(minx, maxx, miny, maxy, text)`: put something in the way of a locked
  point that speaks its text. Call `spawn_collider` from `collider.nvgt` here if you want that
  library's colliders.
- `manual_travel_requested()`: whether the player is asking to travel. The default is shift and
  enter; override it for a different key or for a menu.

What it gives you:

- `spawn_travelpoint(host, minx, maxx, miny, maxy, destmap, destx, desty, endtext, looptype,
  opentype, automatic, locked, lockedtext)`: make a point. The loop type and the open type are
  sound names, played as `sounds/<name>.ogg`. A locked point with no text says "Locked.".
- `travelcheck(host)`: call it every frame. It moves the player and loads the map when they are
  inside a point and either the point is automatic or the player asked.
- `destroy_all_travelpoints(host)`: stop every looping sound, stop the opening sound, and forget
  the points. Travelling calls it for you.
- `door_at(x, y)`: whether a travel point covers a tile.
- `travelpoints`: the points themselves, each with its rectangle, destination, sounds and
  `travsound` id.

The opening sound plays after the points are stopped, so it is not cut off the moment the map
loads, and it is stopped the next time the points are destroyed.

```
#include "collider.nvgt"
#include "door.nvgt"

class my_host : travel_host {
	sound_pool doors;
	sound_pool sounds;

	sound_pool@ travel_pool() { return doors; }
	sound_pool@ open_pool() { return sounds; }
	double player_x() { return me.x; }
	double player_y() { return me.y; }
	void set_player_position(double x, double y) { me.x = x; me.y = y; }
	void load_map(const string&in destmap) { gm.load_map(destmap); }
	void after_travel() { current_zone = ""; check_zone(); wt.update(gm, me.x, me.y); }
	void spawn_locked_collider(double minx, double maxx, double miny, double maxy, const string&in text) {
		spawn_collider(int(minx), int(maxx), int(miny), int(maxy), text);
	}
}

void main() {
	my_host host;
	spawn_travelpoint(host, 10, 12, 10, 12, "caves", 4, 9, "you go down", "door", "enter", true, false);
	spawn_travelpoint(host, 20, 22, 20, 22, "vault", 1, 1, "", "door", "enter", false, true, "The vault is locked.");
	while (true) {
		wait(5);
		travelcheck(host);
	}
}
```

`tests/door_selftest.nvgt` checks an automatic point, a manual one, a locked one that refuses
and speaks its text, `door_at`, the sound ids it makes and destroys, and a host with no pools
at all, using pools that record instead of playing. It runs headless in CI with the others.

## hazard

Hazards: rectangles on a map that kill the player on entry, each with a looping sound fixed on
the rectangle so the danger can be heard from outside and avoided.

The library knows nothing about your game. Everything arrives through a `hazard_host` you
subclass:

- `pool()`: the `sound_pool` the hazard sounds play in. With a null pool the hazards are silent
  and a kill skips the death sounds and its pauses.
- `player_x()` and `player_y()`: where the player is, for the listener and for the entry test.
- `spawn_platform(minx, maxx, miny, maxy, kind)`: put the hazard's block into the world. The kind
  is the string "hazard", as in the game this came from.
- `on_hazard(minx, maxx, miny, maxy, type)`: what happens when the player walks in. The default
  keeps the original timing: the game over sound, 600 ms, one of the kill sounds, 500 ms, then
  `killed()`. Override it for an instant death, a death screen, or a countdown.
- `killed()`: the game's own death, such as health to zero, reset and back to the menu.

What it gives you:

- `spawn_hazard(host, minx, maxx, miny, maxy, type)`: make one. The type names the sound,
  played as `hazard<type>.ogg`.
- `hazardcheck(host)`: call it every frame. It moves the listener to the player and kills once
  for a hazard the player has walked into.
- `move_hazard(host, h, minx, maxx, miny, maxy)`: move a hazard, taking its sound and its range
  with it.
- `destroy_all_hazards(host)`: stop every hazard sound and forget the hazards.
- `hazard_at(x, y)`: whether a hazard covers a tile.
- `hazards`: the hazards themselves. `armed` is yours to switch one off; `triggered` is set the
  moment one kills, so standing in a hazard cannot kill twice.

Two things changed from the original, both bugs rather than taste:

- **The warning stayed where the danger is.** The old check moved each sound's range with the
  player's own offset from the rectangle, every frame, which dragged the warning around and
  made it useless as a positional cue. The range is now the rectangle's own size, set once when
  the hazard is made and again when it moves, and the only thing that moves each frame is the
  listener. A hazard you walk towards gets louder; one you back away from gets quieter.
- **The listener and the sound were the wrong way round.** The loop was played with the
  rectangle as the listener and the player as the sound, which pans everything backwards. The
  player is the listener and the rectangle is the sound now.

```
#include "collider.nvgt"
#include "hazard.nvgt"

class my_host : hazard_host {
	sound_pool sounds;

	sound_pool@ pool() { return sounds; }
	double player_x() { return me.x; }
	double player_y() { return me.y; }
	void spawn_platform(double minx, double maxx, double miny, double maxy, const string&in kind) {
		spawn_collider(int(minx), int(maxx), int(miny), int(maxy), kind);
	}
	void killed() {
		health = 0;
		reset();
		mainmenu();
	}
}

void main() {
	my_host host;
	spawn_hazard(host, 400, 460, 300, 340, "lava");
	while (true) {
		wait(16);
		hazardcheck(host);
	}
}
```

`tests/hazard_selftest.nvgt` checks spawning, the sound's position and range, the range staying
on the rectangle while the player moves, a kill happening exactly once, a switched-off hazard
not killing, moving a hazard, the default death sequence in its original order, and destroying
everything without leaving a sound behind. It runs headless in CI with the others.

## game_skeleton: a game to start your own from

A small side-scrolling audio game, and the place to start if you want to build one. It has a
menu, a player with gravity and a jump you can use a few times before you land, a camera that
follows and stops at the level edge, two levels, items to pick up, enemies that cost health, a
pit to fall in, lava that kills, a door to the next level, positional sound, and solid ground.
Everything speaks and everything is a key.

It is also how the libraries fit together: the solid blocks in a level are `collider.nvgt`, the
way from level 1 to level 2 is `door.nvgt`, the lava is `hazard.nvgt`, the ground you are walking
on and the footstep it makes are `map.nvgt`, everything you hear is `sound_pool.nvgt` placed where
it is in the level, and the title menu is NVGT's own `menu.nvgt`.

Run it from the repository root:

    nvgt examples/game_skeleton/skeleton.nvgt

The game is `include/game_skeleton.nvgt`; the file in the examples folder only gives it a sound
pool and a `main()`, so the whole game can be included by a test or by your own script.

**What to change first, in order:**

1. `load_level_1()` and `load_level_2()`: the ground, the platforms, the items, the enemies, the
   lava and the door. Every level is a few calls; add a solid, add an item, add an enemy.
2. `walk_speed`, `jump_speed`, `gravity` and `step_seconds` at the top of the file, for how it
   feels.
3. `handle_input()` for the keys, `check_item_collisions()` and `check_enemy_collisions()` for
   what picking something up and touching something does.
4. `say()` and `play_at()` for how it talks and how it sounds.
5. The surfaces: each level lays them down with `map.set_range`, and the footstep changes with what
   you are standing on. Change a range to change the floor, and the sounds are the numbered files
   in `examples/game_skeleton/sounds/movement/`.

**Keys:** left and right or A and D walk, up, W or space jumps, F1 reads the controls, F2 reads
your health, your score, what is left and where you are, R starts the level again, 1 and 2 load a
level, escape goes back to the menu.

**About the menu.** It is NVGT's `menu` class, with wrap, first letter navigation, and the click,
select, wrap and edge sounds, Play Game and Exit Game, and a spoken welcome. Two things about it:

- NVGT's menu does first letter navigation itself (`first_letter_nav`, on by default), so there
  is nothing to fake there.
- It has no `sidescroll` setting. The original menu set one; this NVGT build's `menu` has no such
  flag, so the skeleton does not set one. If you want sideways scrolling in a menu, that is a
  change to make in your own copy.

Play Game runs level 1, escape goes back to the menu, and Exit Game leaves the loop and returns
from `start_game()`.

`tests/game_skeleton_selftest.nvgt` runs it without a keyboard, a window or an audio device: the
gravity and the jump arc, the jump cap, walls, the camera stopping at the edges, picking things
up, an enemy costing health once per cooldown, the door changing level, a pit costing health, the
lava killing, and a jump playing its sound through a pool that records instead of playing.

## nv_form: Ivan Soto's form library

A modern replacement for NVGT's legacy `form`, written by **Ivan Soto** and carried here unmodified
under his MIT licence, 2025. The licence text is at `include/nv_form/LICENSE.txt`, his own README and
changelog sit beside it, and the per-method documentation he wrote is in `docs/nv_form`.

It is a directory rather than one file, so it is included with its path:

```
#include "nv_form/form.nvgt"
```

What it gives a game:

- Twelve controls added by name: `add_button`, `add_link`, `add_input`, `add_spin`, `add_checkbox`,
  `add_list`, `add_switch`, `add_slider`, `add_progress_bar`, `add_tree_view`, `add_table` and
  `add_keyboard_area`. Each returns the control, so it can be set up further.
- A tab control with pages, a context menu a control can carry, and a suggestion manager for
  autocompletion. Those three are made directly rather than through an `add_` helper.
- An event dispatcher on every control (focus gained and lost, fire, input), a callback per control,
  and a `background_callback` on the form itself.
- Shortcuts parsed from key names: `parse_nv_shortcut("Ctrl+Shift+A")`, with double and triple taps
  written `Ctrl+A*2`. A control can be given one, and the form routes key presses to it.
- Per-control speech flags, a keyboard echo the form pushes into its inputs, a cursor and selection
  model with copy, cut and paste permissions, password masking, read only and multiline fields, and
  a maximum length counted in characters rather than bytes.
- Error codes: every refusal sets one and `get_last_error` reports the newest. The form does not
  throw.

How it was checked here. Compiler NVGT 0.90.0-dev built 15 December 2026. All six of Ivan's own
scripts build against it and are kept in `examples/nv_form`. `tests/nv_form_selftest.nvgt` runs 82
checks in CI with the other selftests: the control list, ids, types, positions, the primary and
cancel flags, a full form, focus and navigation including wrap and hidden controls, the shortcut
parser, the list, table, tree, switch, slider, progress bar and input field, and the error codes.

It opens a form window with the screen title left alone and silent set, which is what makes the
control list reachable: `add_control` refuses to work before a window exists. That works with no
display. What it cannot check is anything that needs a real window, a key press or a speaker. The
progress bar's update tone is one of those: this machine has no audio device, so the tone is
reported as a skip rather than quietly passed. Behaviour under real keys is Ivan's own scripts' job,
on a machine with a display.

Things worth knowing, kept in `docs/nv_form/NOTES.md` with the reasons: `get_selections()` on a list
box is declared as a property but only compiles when it is called with parentheses in this build; the
documentation page for the shortcut parser was named and titled `nv_parse_shortcut` when the function
is `parse_nv_shortcut` (the page has been renamed and its title corrected); a window has to exist
before a control can be added; and the progress bar's update tone needs an audio device.

Nothing in the library was changed. The only edit to his files is the include path at the top of his
six scripts, which moved from `tests/` to `examples/nv_form/` and now points at
`../../include/nv_form/form.nvgt`.

## platform_map

A map made of rectangles, each with a tile type, that answers what tile is at a point, what step
sound belongs there, and where a wall pushes you back to. This is the map that shipped inside a
platformer, with the same idea and the same tile layout.

- `platform_map(tiles_root = "sounds/map/tiles/", pool = null)`: the sound root is a member because
  `sounds/map/tiles/<tile>/<tile>step<n>.ogg` is one game's convention, and nothing is played when
  the pool is null, which is what lets the whole thing be tested without an audio device.
- `add_platform(minx, maxx, miny, maxy, type)`, `count`, `clear()`.
- `tile_at(x, y)`: the type of the first rectangle containing the point, or `""`.
- `is_wall(tile)`, `bump_sound_for(tile)`, `step_sound_for(tile)` (with `step_variants`, 5 by
  default, choosing the numbered file).
- `bounce(facing, x, y)`: moves the coordinates you give it.
- `play_step(x, y, facing)`: looks up the tile, plays the bump and pushes the player back if it is a
  wall, otherwise plays the step sound, and returns the tile.

The original was four free functions over a global array, and it read three globals out of its game:
the player's position (`me`), the direction it was facing, and a `sound_pool` called `p`. A module
cannot have those, so the map is a class, the pool is a constructor argument, the position and facing
are passed in, and the sound root is configurable.

The original's names stay as free functions over one default map, so code that called
`create_platform()`, `gt()` and `clear_map()` works unchanged. `playstep()` and `bounce()` could not
keep their names, because they took the player and the pool out of the host game's globals; they are
`play_step(x, y, facing)` and `bounce(facing, x, y)` on the map now.

Two behaviour bugs fixed:

- `bounce()` tested for facing `"eest"`, a typo for `"east"`, so walking into a wall while facing
  east did nothing at all.
- `playstep()` tested for `"wall"` before `"wallbuilding"`, and `"wallbuilding"` contains `"wall"`,
  so the wallbuilding branch could never run: a wallbuilding tile played the ordinary wall bump. The
  specific test comes first now. The general shape is worth knowing: when one needle is a prefix of
  the other, the longer test has to come first or the specific branch is dead.

Also: `tile_at()` reads the tile out of the split fields instead of rebuilding the line and measuring
it, so a coordinate that reprints differently (`1.0` against `1`) cannot trim mid-field; a point on
no platform plays no sound instead of asking for a file with an empty tile name; and `clear()` exists
so a second level does not have to be appended to the first.

This is not `map.nvgt`. That one is a one-dimensional surface grid, an array of tile ids one per x
position, recovered verbatim from its game. This one is two-dimensional rectangles with a wall
concept. They answer different questions and neither replaces the other.

`tests/platform_map_selftest.nvgt` covers 35 checks: the rectangle boundaries, a decimal coordinate,
overlapping platforms and which one wins, wall and wallbuilding detection and their two bump sounds,
the step sound path and a moved root, all four bounce directions and a facing that is not one, a step
on the floor, into a wall and off the map, clearing, and the original's free functions. It needs no
audio device: the map is given no pool.

## game_map

Platforms, walls and zones on top of NVGT's own `coordinate_map`. **`coordinate_map` is an engine
type**, not a library: it is in NVGT's reference under Game World, with `coordinate_map::add_area()`
and `coordinate_map_area` in the engine itself, so this module needs no vendored dependency and no
include.

This is a class that shipped inside a game, with its public surface kept as it was, because the point
of it is that the copies in the games can be swapped for it mechanically rather than rewritten:

- `platform(minx, maxx, y, tile, zone = "", priority = 0)` and the four-coordinate form.
- `wall(minx, maxx, miny, maxy, type)`, which stores the tile `"wall"+type` at priority 1.
- `is_wall(x, y)`, `enable_area(x, y, priority = -1)`, `disable_area(x, y, priority = -1)`.
- `g[x, y]` for the tile, `g.opIndex(x, y, true)` for the zone, and `g.opIndex(x, y, 2)` for the area
  handle itself.
- `maxx` and `maxy` track a bounding box as platforms are added, with a ten unit margin on `maxy`.

Three things it got wrong, each settled against the engine's own reference rather than guessed:

- **Priority.** `get_area()`'s priority defaults to -1, which means "consider every area and return
  the highest priority one", while 0 or more means "only areas below this priority". The original's
  lookups passed three arguments and so got -1, which was right. Its `enable_area` and
  `disable_area` passed their own argument, which defaulted to 0, and 0 finds nothing, so with the
  default argument those two could never find an area at all. They default to -1 now.
- **The wall test was a prefix.** `is_wall` tested `data1` with a prefix and `wall()` builds
  `"wall"+type`, so any tile whose name began with "wall" read as a wall. Areas now carry their role
  in `data3` (`"wall"` or `"floor"`) and the test compares that. Same trap as `platform_map`.
- **The `opIndex` overload set** resolved a bare `0` between an `int` and a `bool` overload. Every
  form goes through one private helper now, so adding an overload cannot change where a call lands.

One thing added because the pair could not work without it: a disabled area is removed from the map,
so a lookup cannot find it to put it back. `disable_area` remembers the areas it took out, and
`enable_area` restores the one at that point. That keeps handles to unframed areas alive, which is
bounded by how many a game disables.

Kept as it was on purpose: the `platform()` parameters shadow the `maxx` and `maxy` fields they
update, so named-argument calls still work, and the `maxy` margin is still ten.

`tests/game_map_selftest.nvgt` covers 27 checks: empty map, floors, walls, a floor called
"wallpaper" that must not read as a wall, zones, the area handle, priority order with a wall over a
floor and the floor reachable underneath, disable and enable including an area that is not there,
the bounding box and its margin, and reset. It needs no audio device and no window.

## map

The level's surface grid and the sounds that come off it: one surface id per x position, and for
each surface a folder of numbered footstep files under `sounds/movement/`, plus landing, turning
and wall sounds. It needs nothing but `file_exists`.

- Surface ids: `TILE_GRASS`, `TILE_GRAVEL`, `TILE_WOOD1`, `TILE_WOOD2`, and `TILE_COUNT`.
- `game_map`, of which the module keeps one called `map`: `resize(width, height)`,
  `initialize(tile)`, `get_tile(x)`, `set_tile(x, tile)`, `set_range(from_x, to_x, tile)`,
  `in_bounds(x)`, `folder_at(x)`, `footstep_path(x, index)`, `footstep_at(x)`, `footstep_count(x)`,
  `land_at(x)`, `fall_at(x, variants)`, `turn_sound()` and `wall_sound()`.
- `get_tile_folder(tile)` maps a surface to its folder, and `get_how_many_footsteps(tile)` to how
  many numbered files it cycles through.

What it does, including the quirks it keeps on purpose:

- A tile outside the grid reads as grass and cannot be set; `set_tile` refuses a surface id that is
  not one of the four.
- `set_range` includes both ends and swaps reversed ends, so `set_range(9, 7, tile)` fills 7, 8 and 9.
- Grass cycles through six footstep variants while the other three cycle through eight. All four
  folders ship eight numbered files, so grass 7 and 8 are never played. That is how the original
  was, it is not a bug, and it is left alone.
- `footstep_count` answers eight for any tile above zero, valid surface or not. `footstep_path` is
  what returns an empty string when the surface has no folder, so a caller can skip the play.
- `fall_at` only offers a path when the file is really there, so gravel, which ships no fall files,
  gives an empty string and the caller falls back to the landing sound.

```
#include "map.nvgt"

void main() {
	map.resize(40);
	map.set_range(0, 20, TILE_WOOD1);
	map.set_range(21, 39, TILE_GRAVEL);
	print(map.footstep_path(5, 1));    // sounds/movement/wood1/1.ogg
	print(map.footstep_path(30, 1));   // sounds/movement/gravel/1.ogg
	print(map.land_at(5));             // sounds/movement/wood1/land.ogg
}
```

**Two things to know before including it.** The module declares the globals `get_level_width` and
`get_level_height` as read-only properties, and in this NVGT build that reserves the names
`level_width` and `level_height` for the whole script: a game with its own variables by those names
gets "The property has no set accessor". The skeleton calls its own `world_width` and `world_height`
for exactly that reason. And the one local in `set_range` that was called `any` is now `any_set`,
because `any` is a reserved word in this build; nothing else about the function changed.

`tests/map_selftest.nvgt` checks the defaults, the refusals, the ranges, every folder and path, the
six-against-eight quirk, the variant bounds, the empty answers, and the one fall sound that is
really on disk, using a fixture file under `tests/sounds/`. It runs headless in CI with the others.

## music_system

Adaptive music, standing in for the ELIAS middleware the original game used, which cannot load
here: elias.dll is 32-bit and NVGT is 64-bit, and an NVGT plugin is a DLL in the same process, so
it inherits the same limit. It turns out not to matter. ELIAS' job was to pick a stem, and the
stems are loose files named `sounds/music/base/audio/<track>_<key>_<level>.ogg`, where key 0 is
day, 1 is night, and level is the urgency. Every stem of a track is the same performance at a
different intensity, so a key or urgency change is a crossfade at the same playback position, and
a track change restarts from the beginning.

**It needs the music files to be heard.** None are shipped with it: the module reads which
combinations exist off the disk, so it works with whatever pack is in that folder. With no stems,
the calls that would play report failure rather than pretending, and everything else still works.

**It also runs on a machine with no audio device.** Constructing a `sound` there throws, and the
engine's second attempt in the same process does not throw again, it stops the program, so the
module asks once, remembers the answer in `music_audio_unavailable`, and from then on every sound it
would make is a null: the calls report failure, the state still records what was asked for, and the
game keeps running. That is what lets its selftest run on a CI runner, and what keeps a game from
dying on its second request for music.

The API mirrors the ELIAS calls recovered from the original, so old call sites port unchanged:

- `music.setup()` scans the folder. Call it once at startup.
- `music.request_change(track, fade_ms)` changes track and restarts.
- `music.set_key(key, fade_ms)` and `music.set_urgency(level, fade_ms)` crossfade at the current
  position.
- `music.set_stinger(filename)` plays one shot over the loop.
- `music.pause(fade_ms)`, `music.resume(fade_ms)`, `music.stop(fade_ms)`, `music.close()`.
- `music.get_key()`, `music.get_urgency()`, `music.get_track()`, `music.get_playing()`,
  `music.get_volume()`, `music.set_volume(db)`. Read them with the brackets: they were `property`
  accessors in the original, and this build reserves the property name and then refuses the field
  of the same name, so they are plain methods here.
- `music.loop()` once a frame, so a faded-out stem is closed instead of leaking a voice.
- `music_stem_filename(track, key, level)` builds a name; `music_stem_index` holds what exists,
  with `scan()`, `has_track`, `exists`, `max_level` and `resolve`.

Volume is in dB, where 0 is full scale and -100 is silence. Urgency is clamped to what a track
actually has, and a key with no stems falls back to the other key, which is what the original did
for the day-only tracks.

```
#include "music_system.nvgt"

void main() {
	music.setup();
	music.set_volume(-6.0);
	music.request_change(1);
	while (true) {
		music.loop();
		wait(16);
	}
}
```

**Two things about this NVGT build.** The module is called music_system.nvgt rather than
music.nvgt because NVGT ships a music_manager include; including both in one script compiles with
no clash, and this build's music.nvgt declares no global called `music`.

And seeking, which is the whole trick: this build has `sound.seek(...)` and `sound.position`, both
in milliseconds, with no `seek_in_milliseconds` or `cursor_milliseconds`, so the crossfade uses
those. Seeking works: a seek to 1500 reads back 1500.

**The crossfade offset comes from the module's own clock, not from the engine.** The engine cursor
cannot be relied on here: with the container's PulseAudio null sink, `sound.position` stayed at 0
for a whole second of playback while the sound reported playing, for a wav and an ogg alike. If
that is the engine rather than the device, then a key or urgency change reading the cursor would
seek to zero and restart the stem at the top every time, which is the one thing this module exists
to avoid. So `music_clock` counts for itself: it starts when a stem starts, freezes while paused,
runs on from where it stopped when resumed, and wraps round the stem's length so a long session
still lands in the right place. The engine is only ever allowed to push it forward, so a zero or a
backwards jump cannot drag it back. That makes the behaviour deterministic and testable without a
device, which is what the selftest does: it runs the clock forward and checks the offset a change
aims at.

`tests/music_system_selftest.nvgt` checks the stem index against a fixture folder, the tracks it
finds and their order, the levels each track and key has, the fallbacks and clamps in `resolve`,
the file name builder, and the volume and pause state, with no audio at all. It runs headless in CI
with the others.

## scoreboard

Local high scores: one entry per game, a table that sorts itself, and a file that keeps it
between runs.

- `score_entry`: the player's name, the round they reached, an accuracy percentage, the moment
  it was scored, and the correct and total swap counts. The accuracy is correct swaps over
  total swaps times 100, and a game with no swaps scores 0 instead of dividing by zero.
  `set_swaps` works it out again if the counts are changed by hand.
- `scoreboard(filename, key)`: the table. Both arguments have defaults
  (`data/scores.dat` and the key below), and the file is loaded as soon as the object exists.
- `add_localscore(name, round, total_swaps, correct_swaps)`: adds an entry with the current
  time, sorts, trims to the cap, and saves.
- `sort_scores()`: round reached first, highest first, then accuracy, highest first. The
  comparison is strict, so two entries that tie on both keep the order they were added in, on
  every sort and after a reload. An identical pair never swaps places between runs.
- `max_entries`: how many scores are kept, 10 by default, which is what the original did. Set
  it to another number, or to 0 for no cap at all. `is_high_score(round, accuracy)` uses it to
  say whether a new score would get in.
- `get_score_count()`, `clear_scores()`, `load_scores()`, `save_scores()`.
- `entry_text(i)` and `entry_details(i)`: the one-line summary and the detail block, ready to
  put in a menu. The original opened a menu of its own with the game's menu object, an alert,
  a yes/no box and speech; that stays in the game, and the library gives it the words.
- `format_timestamp(stamp)`: the date in UTC, worked out from the stamp.

**The file and its key.** Scores are kept in an ini file through the `ini.nvgt` that ships with
NVGT, under a section named by a hardcoded key,
`ScoreDataKey2024AscendingMatchLocalHighScores`. That key is what ties a file to this game:
change it and the old file stays on disk but is no longer read, so the scores in it are
orphaned. Leave it alone unless you mean to start fresh, and pass your own key only if you
want a second, separate table.

A missing file, a file that will not load, and a file that loads with nothing readable in it
all leave an empty table: nothing throws, and the next save writes a good file. A name with a
tab or a line break in it is cleaned on the way out, because the file is line based.

```
#include "scoreboard.nvgt"

void main() {
	scoreboard scores;
	string player_name = "Sam";
	int round_reached = 7;
	int total_swaps = 40;
	int correct_swaps = 34;
	double accuracy = 85.0;
	if (scores.is_high_score(round_reached, accuracy))
		scores.add_localscore(player_name, round_reached, total_swaps, correct_swaps);
	for (int i = 0; i < scores.get_score_count(); i++)
		print(scores.entry_text(i));
}
```

`tests/scoreboard_selftest.nvgt` checks it with real files under `tests/tmp_scores/`, so the
saving and loading are proved too: the accuracy maths including no swaps at all, the sort order
with a tie on the round and a tie on both, the cap and no cap, every field surviving a save and
a reload, a missing file, a corrupt file, a name with a tab and a line break, clearing, and
the strings a menu shows.

## wall_tones

Four looping tones that say where the walls are: one each for left, right, up and down, each
playing only while there is a wall in that direction within range, louder as the wall gets
closer, panned to its side.

**What the caller supplies.** The module never reads a map of its own. `update` takes a
`wall_solid`, an object with `is_solid(x, y)`, so it works with `collider.nvgt`, with the map
module, or with whatever a game already uses:

```
#include "collider.nvgt"
#include "wall_tones.nvgt"

class my_walls : wall_solid {
	bool is_solid(int x, int y) { return collider_index_at(x, y) >= 0; }
}

void main() {
	my_walls walls;
	wall_tones tones(4);
	tones.start();
	// once a frame
	tones.update(walls, player_x, player_y);
}
```

The default `wall_solid` says nothing is solid, so passing one by mistake is silence, not
wrong information.

- `wall_tones(max_distance)`: the range in tiles, 4 by default.
- `start()` and `stop()`: `stop` frees all four sounds, so starting and stopping repeatedly
  does not leak and leaves no stale handle. Sounds are made the first time a tone is needed,
  so a game that starts the tones and never comes near a wall never opens one.
- `update(solid, x, y)`: once a frame, with the player's tile.
- `plan(solid, x, y)`: works out what the four tones should be doing without touching a sound,
  into `tone_distance`, `tone_volume` and `tone_pan`, indexed left, right, up, down. `update`
  calls it, and a game that wants to show the same information another way can read it.
- `set_files(left, right, up, down)` and `set_volume_range(min, max)`: the four sound files and
  the volume in dB at the quiet and loud ends. The defaults are `sounds/wall_left.ogg`,
  `sounds/wall_right.ogg`, `sounds/wall_north.ogg` and `sounds/wall_south.ogg`, with -24 dB at
  the edge of the range and 0 dB next to the wall.
- `volume_for_distance(dist)`, `audible_at(dist)`, `pan_for_direction(dx)`,
  `find_wall_distance(solid, x, y, dx, dy)`: the pieces, for a game that wants them on their own.

**The three things that changed from the original, all of them bugs.** The volume curve divided
by `max_distance - 1`, which is zero at a range of one; a range of one now means the wall right
next to the player and sounds at max volume. A wall exactly at the range was excluded, so a
range of four only sounded for walls one to three tiles away; a wall at exactly the range is
now the far edge of hearing, at min volume, which is what the curve was built for. And the
sounds were created but never freed on stop, and only loaded when not active; each tone's sound
is now made when first needed and freed by `stop`.

`tests/wall_tones_selftest.nvgt` checks the volume curve and its ends, the squared shape, a
range of one, a wall at exactly the range and past it, a wall in each direction with the right
pan, the nearest wall winning, nothing solid, no solid test at all, a custom volume range, and
twenty start and stop pairs freeing every handle. It needs no audio device: it checks the plan,
not a heard tone.

## weapons

**The full weapon module. `weapons_simple.nvgt` is the light one, and the two are
alternatives: both declare `weapon`, `weapon_type` and `weapon_manager`, so a game includes one
or the other and never both. Including both does not compile.**

Weapons and bullets: a weapon with a name, type, damage, range, ammo, jamming, reload time and
shot delay, and a bullet that flies from one point towards another, hits something, or runs out
of range.

```
#include "weapons.nvgt"

class my_targets : bullet_target {
	bool hit(float x, float y, float z) { return collider_index_at(int(x), int(y)) >= 0; }
}

void main() {
	weapon_manager guns;
	my_targets targets;
	guns.set_targets(targets);
	int pistol = guns.add_weapon("pistol", false, 12, "9mm", 12);
	guns.get_weapon(pistol).set_sounds("sounds/fire.ogg", "sounds/reload.ogg", "sounds/jam.ogg", "sounds/empty.ogg");
	guns.shoot(pistol, px, py, pz, tx, ty, tz);
	guns.update(px, py, pz); // once a frame, with the listener's position
}
```

- `weapon(name, is_melee, ammo, ammo_type, max_ammo)`: the weapon. `can_shoot()`,
  `attempt_shoot()`, `reload(amount, ammo_type)`, `clear_jam()`, `get_status()`, and getters and
  setters for damage, range, jam chance, reload time, shot delay and the four sounds.
- `jam_chance` is a whole number percent from 0 to 100: 0 never jams, 100 always does. A jam
  blocks shooting until `clear_jam`, which refuses until `reload_time` milliseconds have passed
  since the jam, so unjamming costs the same time a reload does. A shot that jams does not use a
  round.
- `reload` adds up to the space left and never more, and refuses a full weapon, the wrong ammo
  type, a melee weapon, and an amount of zero or less. A weapon with no ammo type set takes any.
- A weapon waits `shot_delay` milliseconds after it is made before its first shot, which is what
  the original did.
- `bullet(start, destination, weapon, owner)`: flies in a straight line at `speed` units a
  second. `update(delta_time, pool, target)` moves it, asks the `bullet_target` whether it hit
  something there, and expires it once it has travelled its weapon's range. A bullet that
  expires first never asks about a hit, which is the original's order.
- `bullet_target`: what the caller supplies, one method `hit(x, y, z)`. The module has no idea
  what a wall or a player is. The default hits nothing.
- `weapon_manager`: a list of weapons and of live bullets, the sound pool, `shoot`,
  `reload_weapon`, `clear_weapon_jam`, `update` and `set_targets`. A bullet that finishes is
  dropped from the list. Sound names left empty are not played, so a game can set them one at a
  time.

**The pathfinding is not here, on purpose.** The original's `bullet` could be handed a
`pathfinder` and would follow the waypoints it returned, counting arrival at the last one as a
hit, and the manager applied one to every bullet it made. That turns a bullet into a homing
missile, and it needed a pathfinder type the module never defines, so as shipped it could not
compile on its own. A bullet is a straight line; a game that wants a guided projectile can steer
its own bullet through the position and state it can read here, with its own pathfinding. The
line in the file's own header that mentions pathfinding is left as it was, with a note under it.

`tests/weapons_selftest.nvgt` checks the reload boundaries (full, the exact space left, the
wrong type, zero and negative amounts, melee), jamming at 0, 50 and 100 percent, that a jam
blocks shooting, that clearing it restores shooting, that a jammed shot uses no ammo, the shot
delay refusing a second shot in the same tick, bullets that hit, expire and do neither, and the
manager's weapons, bullets, reload, jam clearing and target. No sound device is needed.

## weapons_simple

**The simple weapon module. `weapons.nvgt` is the full one, and the two are alternatives: both
declare `weapon`, `weapon_type` and `weapon_manager`, so a game includes one or the other and
never both. Including both does not compile, and the error does not say why: it is three
"Name conflict" errors in the second file included, naming those three names.** If you see that,
you have included both weapon modules.

The light version: a weapon with ammo, jamming, damage and range, and a manager that holds
several of them, with no bullets and no sound pool. For a menu-based game that wants the maths
and none of the moving parts.

```
#include "weapons_simple.nvgt"

void main() {
	weapon_manager guns;
	int pistol = guns.add_weapon("pistol", false, 12, "9mm", 12);
	guns.get_weapon(pistol).jam_chance = 5;
	if (guns.shoot(pistol))
		print("bang");
	guns.reload(pistol, 12, "9mm");
	string[] lines = guns.get_all_weapons_status();
	for (uint i = 0; i < lines.length(); i++)
		print(lines[i]);
}
```

- `weapon(name, is_melee, ammo, ammo_type, max_ammo)`: the fields are public here, so a game
  sets `damage`, `range`, `jam_chance`, `reload_time`, `shot_delay` and the four sound names
  directly. `can_shoot()`, `attempt_shoot()`, `reload(amount, ammo_type)`, `clear_jam()` and
  `get_status()`.
- `reload` fills up to the space left and never past it, and refuses a full weapon, the wrong
  ammo type, a melee weapon, and an amount of zero or less.
- `jam_chance` is a whole-number percent from 0 to 100. A jam blocks shooting until
  `clear_jam`, which refuses until `jam_clear_time` milliseconds have passed (1000 by default).
- A weapon waits `shot_delay` milliseconds after it is made before its first shot.
- `weapon_manager`: `add_weapon`, `get_weapon`, `shoot`, `reload`, `clear_jam`,
  `get_weapon_status(id)` and `get_all_weapons_status()`.

**How it differs from the full module**, since a game has to pick one. The reload maths is the
same code and was fixed the same way (both accepted a zero or negative amount, both refuse it
now). The jam logic differs in one place: this module waits `jam_clear_time`, which is 1000
milliseconds, while the full one waits `reload_time`, which defaults to 2000. The status string
is a different format. The defaults differ: jam chance 0 here against 5, reload time 3000
against 2000, shot delay 250 against 100. And this one has public fields where the full one has
get_ and set_ methods.

`tests/weapons_simple_selftest.nvgt` checks the reload boundaries (the amount that exactly
fills the space, the full weapon, the wrong type, zero and negative amounts, melee), jamming at
0, 50 and 100 percent, a jam blocking a shot and clearing restoring it, the shot delay, both
status strings exactly, and the manager adding, selecting, shooting, reloading and reporting.

## achievement

Achievements: a name and a description each, a global list of them, a query for whether one has
been given, and a file that keeps them between runs.

```
#include "achievement.nvgt"

void main() {
	give_ach("First Steps", "You left the house.");
	if (has_ach("First Steps"))
		print("already earned");
}
```

- `achievement(name, description)`: the record, with `achname` and `achdis`.
- `achievements`: the global list, as it was in the original.
- `give_ach(name, description)`: announces the achievement, adds it and saves. It refuses a name
  that has already been given, so nothing can appear twice, and returns false when it refuses.
- `has_ach(name)`: whether it has been given. `ach_count()` and `get_ach(index)` read the list.
- `load_achievements()` and `save_achievements()`, plus `clear_achievements()` to empty the list
  in memory without touching the file. `achievement_file` is the file name, `achs.txt` by
  default.
- `achievement_speech`: set it to false for a silent game.

**Announcing.** The name is spoken first and the description follows it, through NVGT's own
`speech.nvgt`: `speak(name, true)` then `speak(description, false)`, so the description queues
behind the name instead of cutting it off. Speech is not a dialog, so the game does not stop
while it plays. The original showed a dialog with the description only, so the name was never
heard and a modal window stopped the game; both of those are gone.

**The file.** One achievement per line, the name and the description separated by a tab. A tab,
a line break or a backslash inside either one is escaped on the way out and put back on the way
in, so a description with a line break in it survives a round trip, and so does a name with a
tab in it. A missing file leaves the list as it is; a line that makes no sense is skipped rather
than guessed at.

Two things about this build worth knowing, both found while porting it. There is no `savedata`
class here, so this is plain file reading and writing. And reading opens with `"rb"`, not the
original's `"rw"`: this build accepts `"rw"`, but it creates the file when it is missing, which
a load should never do.

The original's `save_to_file` wrote the three letters "ach" and its `load_from_file` read the
file and threw the result away, so nothing was ever kept. Both work now, and the selftest proves
the round trip.

`tests/achievement_selftest.nvgt` checks giving one, refusing a repeat, the query, a save and
reload restoring both fields, a name with a tab in it, a description with a line break in it, a
backslash and a literal escape sequence, a missing file, a file with junk lines, the escape
functions on their own, and speech being allowed without blocking.

## audioutils

Synthesis and audio buffers: build a sound in memory as an array of floats, shape it, and hand
it to a sound object without a file on disk.

```
#include "audioutils.nvgt"

void main() {
	float[]@ tone = sinewave(440, 500, 0.8);           // 440 Hz for half a second
	float[]@ shaped = adsr_envelope(tone, 10, 50, 0.7, 200);
	sound@ s = push_audio(shaped);
	s.play();
}
```

- `pack_audio(data)` and `unpack_audio(bytes)`: a float array to bytes and back.
- `sinewave`, `saw_wave`, `pulse_wave`, `triangle_wave`: `(freq, dur_in_ms, amp, sr)`. `silence`,
  `dc_offset`, `white_noise`.
- `amplitude`, `flip_polarity`, `ringmod` with `pad_shortest`, `apply_curve`, `adsr_envelope`.
- `downsample(data, factor)`: every `factor`-th sample, into a shorter array. `downsample_zeros`
  keeps the length and zeroes the samples in between.
- `wav_bytes(data, sr, channels)`: a WAV file in memory, 16 bit, from floats. Added because
  `push_audio` needs it in this build; it is useful on its own.
- `push_audio(data_or_bytes)` and `push_audio(sound, data_or_bytes)`: a sound object with the
  audio already in it.

**Changed signature: `adsr_envelope`'s sixth argument is the curve, not the sample rate.**
When the curve was added it went in front of the sample rate, so
`adsr_envelope(data, attack, decay, sustain, release, sr)` now reads that sixth argument as a
curve: the envelope comes out almost flat and the sound renders at 44100 instead of your rate.
That is a break that builds cleanly and sounds wrong, so it is spelled out here. An integer or
`uint` sample rate in that position is recognised and treated as the sample rate (there is an
overload for it, and the selftest pins it). A `float` sample rate and a curve of `0` cannot be
told apart, so write either of these when it matters:

```
adsr_envelope(tone, 10, 50, 0.7, 200, 2.0, 48000);       // curve then sample rate
adsr_envelope(tone, attack: 10, decay: 50, sustain: 0.7, release: 200, sr: 48000);
```

**Frequencies at and above the sample rate.** A wave above half the sample rate cannot be
represented, so the frequency is clamped to Nyquist: asking for 30 kHz at 44.1 kHz gives the
22.05 kHz wave rather than a divide by zero, which is what the original did at any frequency at
or above the sample rate (its period went to zero and it took a remainder against it). A
frequency of zero has no wave to draw and gives silence. A triangle at exactly the sample rate
used to come out as a constant; it is now the Nyquist wave, which alternates.

**Curves.** `apply_curve(value, curve)` shapes a value from 0 to 1 by `pow(value, 1 / curve)`:
curve 1 is a straight line, 2 starts fast and finishes slow, and a curve between 0 and 1 bends the
other way. Zero and negative curves have no shape to give and are a straight line rather than a
divide by zero, and the value is held between 0 and 1 so a curve is never asked for the root of a
negative number. `adsr_envelope` takes a curve, and shapes the attack, the decay and the release
with it. The decay applies it to where in the phase it is, not to how far the amplitude has
fallen: shaping the drop itself ends the decay short of the sustain level, and the next phase
then steps up to it, which clicks. The selftest checks that the envelope does not step at any of
the phase joins, for curve 1, 2 and 0.5.

`adsr_envelope` defaults to no attack, decay or release, a sustain of 1 and a curve of 2, so
called with only a buffer it gives the buffer back unchanged.

**Downsampling.** `downsample(data, factor)` gives a shorter array: every `factor`-th sample and
nothing else, so the sample rate is `factor` times lower. To keep the pitch when you play it,
play it at the old rate divided by the factor, because `push_audio` takes the sample rate as an
argument. A factor of one gives a copy rather than the caller's own array, so editing the result
cannot edit the input, and a factor of zero gives a copy too instead of dividing by zero. The
original kept the array the same length and zeroed every sample that was not a multiple of the
factor, which is a gating effect and not a lower sample rate; that is kept, unchanged, as
`downsample_zeros`.

**Envelopes longer than the buffer.** If attack, decay and release together are longer than the
buffer, all three are scaled down together so they fit, and the sustain part takes what is left.
The audio is never stretched: a 10 millisecond blip with a one second envelope gets a squeezed
envelope over the 10 milliseconds. The original computed the sustain length in unsigned
arithmetic, so that case wrapped round to a huge number and wrote past the end of the array. A
phase that works out to zero samples is skipped rather than dividing by zero.

**Pushing audio into a sound, and this build.** `push_memory` does not exist in NVGT
0.90.0-dev, and neither does an empty `load("")` that prepares a sound for it. What exists is
`load_memory(bytes)`, which takes a sound file's bytes. So the float overloads wrap the samples
in a WAV header with `wav_bytes` and load that, and the string overloads take whatever sound
file bytes the caller has. The `stream_end` argument has no equivalent and is accepted and
ignored: a caller that relied on it should not.

**Handles back from a function.** `unpack_audio` and the two `push_audio` overloads that return
a handle build the object locally and return a handle to it. In this build that is safe: value
objects are reference counted, so the handle keeps the object alive after the function returns.
Checked with a user class and with a float array held through a few hundred allocations, and
both kept their contents. It was not checked with a `sound` itself, because the machine this was
ported on has no audio device and creating one there fails; `sound` is a class of the same kind,
but that last step is unproven.

**Two build notes.** `clamp` is built into NVGT with the same signature, so the module does not
define its own: his `clamp(value, min, max)` call sites resolve to the engine's. And there is no
`pi` constant in this build, so the module carries `audio_pi`.

**White noise is a two-valued square wave.** Each sample is `+amp` or `-amp`, never anything
between. `density` runs from 0, which is every sample at `-amp`, to 1, which is a fair coin
between the two, the most noise it can make. The original's halving and multiplying by a hundred
is what produces that, and it is kept on purpose: without the halving, density 1 would be every
sample at `+amp`, which is not noise at all. It is not gaussian noise and it is not a square
wave at a frequency either.

`tests/audioutils_selftest.nvgt` checks the pack and unpack round trip including a byte count
that is not a whole float, every waveform's length and shape, a frequency above the sample rate,
a triangle at exactly the sample rate, zero hertz, silence and dc, amplitude and polarity, ring
modulation of two different lengths, white noise at both densities, an envelope on a buffer far
too short for it, an envelope with no phases at all, the curve at 1, 2, a half and zero, the envelope being
continuous at all three phase joins, downsampling at 1, 2, 3 and 0 and that it copies rather than
shares, the gating variant, and the WAV header and sample conversion down to the bytes.

## Building

Grab NVGT 0.90.0-dev and compile the example:

```
nvgt -c examples/sound_maze/sound_maze.nvgt          # for this machine
nvgt -c -p windows examples/sound_maze/sound_maze.nvgt  # for Windows
```

The product is a zip holding the executable, the NVGT libraries and the bundled
`sounds` folder. `#pragma asset sounds` is already in the example, so the sounds travel
with the build.

Run the headless checks with `nvgt tests/selftest.nvgt`; it prints one line per check
and exits with the number of failures.

## The example: sound maze

Find every beacon before the hunter finds you.

- Arrows move, space grabs a beacon you are standing on, `s` says where you are,
  escape quits.
- Beacons are placed with NVGT's `sound_pool` in 3D. The hunter's growl is positioned
  with the ported `position_sound_2d` pan/pitch maths, so both paths are exercised.
- The menu is the ported `JMenu`, the bindings are the ported `keyconfig` (saved to
  `keymap.txt` next to the exe), the hunter is the ported `FSM`, walls and collisions
  are the ported `j3d`/`phys` forms, the wall set is a ported `group3d`, and the music
  is the ported `bgm` crossfade from `stdlib`.

## What is unproven

- The Windows build compiles here but has not been run on Windows or heard through a
  real sound card. This machine has no audio device at all: NVGT itself crashes on
  `sound.load()` here, so every sound path (fsound, positioning, sound_pool, the BGM
  crossfade) is compile-checked only. The maze logic, menu, keyconfig, collision and
  FSM code ran headless without a crash; the first real audio run is on your machine.
- `cone` and the `heightfield`/`fobj`/voxel solidity parts are not ported, so games
  that leaned on those need work.
- The geometry port is checked by `tests/selftest.nvgt` (58 checks), not by a game that
  has been played to the end.

## bgtcompat: the BGT dialect as bindings

`include/bgtcompat.nvgt` holds what a BGT game needs the engine to mean, as plain functions over
NVGT's own primitives: BGT's pan, volume and frequency scales converted to NVGT's pan, decibels and
pitch and back again, the array length names a decompiled file still calls, and the number-as-hex and
trim helpers a saved game file passes through. Nothing in it opens a window, a sound device or a
thread, so it is checked headlessly:

```
nvgt -I include tests/bgtcompat_selftest.nvgt
```

25 checks, run by CI on every push beside the library selftest. The names carry a `bgt_` prefix
because the CAEpy modules here already define `string_left`, `string_to_number` and friends, and a
compatibility layer that collides with the library beside it is worse than none.

## The legacy_sound plugin test

`tests/legacy_sound_selftest.nvgt` checks NVGT's own `legacy_sound` plugin, the BASS era sound
system the engine still ships so older projects keep running. It is the one test here that loads a
plugin, so it is not in the same shape as the others.

Two pragmas, and the second is the interesting one:

- `#pragma plugin legacy_sound` loads the plugin, which registers its own `sound`, `mixer`,
  `sound_environment` and `pack` classes in place of the engine's.
- `#pragma namespace sound upcoming` moves NVGT's own sound subsystem into the `upcoming`
  namespace. Without it the two registrations collide and the script does not compile at all
  ("Name conflict. 'sound_default_pack' is a virtual property"), so the plain `sound s;` in NVGT's
  sample is the **legacy** class and not the engine's. That is what the sample did not say, and the
  test asserts it rather than assuming it: `set_position` with nine arguments exists only on the
  legacy class, and the engine's class has no such member.

The plugin needs BASS on the loader path. `liblegacy_sound.so` links `libbass`, `libbass_fx` and
`libbassmix`, and without them the plugin fails to load with "failed to load plugin" before any of
this matters:

```
LD_LIBRARY_PATH=<nvgt directory>/lib nvgt -I include tests/legacy_sound_selftest.nvgt
```

The wav it loads is `tests/sounds/legacy_sound_tone.wav`, found beside the test with `find_files`,
rather than the `C:/windows/media/ding.wav` the original sample used. The test creates and reads a
legacy `pack` as well, which needs no audio device at all.

What it can check on a machine with no audio: 13 checks. What it cannot: loading and playing the
wav, because BASS cannot create a stream without a device. That one is reported as a SKIP with the
reason, not quietly passed, and the same call fails for an ogg and for the engine's own class,
which reports "failed to initialize sound engine device".

## nvgt_midi: MIDI files, live notes and a soundfont you can ship

`plugin/nvgt_midi/` is Sam Tupy's MIDI plugin rather than a port: FluidSynth under it, a MIDI file
player, `note_on`/`note_off`, a tick sequencer, per-channel instrument overrides and MIDI keyboard
input. Two things were missing before a game could use it, and both are there now. Its own README
has the details; this is the short version.

The soundfont is **GeneralUser GS 2.0.3** by S. Christian Collins: 128 General MIDI programs, 13
drum kits, 32 MB, under a licence that says in so many words that it may be used in your software
projects and redistributed with its licence file. That licence also records, in the author's own
words, that he cannot be certain where every sample came from. The paragraph is quoted in the
folder's README so it is not discovered after a game ships.

The other thing missing was a way to know it works. `plugin/nvgt_midi/demo/demo.nvgt` runs three
stages and announces each: a live arpeggio, a sixteen second MIDI file written for this repository,
and the same file again with the chord channel locked to a violin, so the channel override is
audible rather than merely present.

Two findings from putting it together, both in the folder's README:

- `nvgt_midi.dll` has FluidSynth 2.5.2 compiled into it and loads no FluidSynth DLL, so the
  `libfluidsynth-3.dll` beside it in Sam's release is not needed by this build.
- That build carries no libsndfile, so an **.sf3** bank will not load. Banks have to be
  uncompressed .sf2. This is why the soundfont here is GeneralUser GS and not the smaller
  MIT-licensed FluidR3Mono, which is only published as .sf3.

Nobody has heard this play. The machine that prepared it has no audio device: the bank was parsed
and checked, the demo was compiled with NVGT 0.90.0-dev against a stub of the plugin's registered
API, and the DLL's imports and build strings were read. The first real run is on Windows with a
sound card.

## rhythm: a rhythm-game engine, audio first

A rhythm game is one of the few genres that works entirely by ear, so this engine has no graphics
and no plugins: offline audio analysis (BPM, onsets, silence, loop points), a real-time beat clock,
a note and judgment layer, audio-cue sequencing, and two human-authorable chart formats.

`include/rhythm/` is a directory of its own, like `nv_form`, because the engine is ten modules
rather than one file. Include the umbrella and everything lives in `namespace rhythm`:

```
#include "rhythm/rhythm_engine.nvgt"

using namespace rhythm;
```

- `rhythm_engine.nvgt` - the umbrella include.
- `includes/analysis.nvgt` - `audio_analyzer`: BPM from a spectral-flux onset envelope and
  autocorrelation, onset times, silence bounds, and loop points with a waveform seam check. It
  decodes once and answers many questions, and never touches the audio device.
- `includes/conductor.nvgt` - `conductor`, the clock: song position to beats, bars and phase,
  scheduling helpers, beat and subdivision crossing detection; plus a songless `metronome`.
- `includes/chart.nvgt` - `beatmap`: taps and holds, judgment windows, combo, accuracy, rank, and
  the early/late wording.
- `includes/sequencer.nvgt` - cue events on the beat, `count_in`, `call_and_response`.
- `includes/sfx.nvgt` - `poly_sound`, a round-robin voice pool, and `make_tone_pcm`, which
  synthesizes a decaying tone, so a game can ship with no audio files at all.
- `includes/patterns.nvgt` - the grid DSL (`parse_grid("x.x.")`) and a `cue_library` of cues,
  roles and nested patterns, with an RHRE `data.json` import.
- `includes/minigame.nvgt` - the framework that ties the conductor, sequencer, beatmap and cue
  library together.
- `includes/chart_io.nvgt`, `includes/rr_format.nvgt` - the two chart loaders: chart JSON, and
  Rhythm-Rage-style `.lvl` text charts.
- `includes/loops.nvgt` - silence trims and loop points applied to a live sound, non-destructively.
- `documentation.html` - the walkthrough that came with the engine, kept as it was.

`include/rhythm/README.md` is the engine's own README: layout, quick start, the core objects, both
chart formats and the gotchas its author wrote down.

### The example: echo

`examples/echo/` is a complete game on the engine, and it ships no audio files: every tone is
synthesized with `make_tone_pcm`, and the patterns are not in the code at all.

The game plays a pattern of tones, then you play it back on the space bar. Six rounds, two notes in
the first and six in the last, a click to count in, and a spoken announcement at the top of each
round and at the end. Space or enter answers, escape quits, R plays again. It is the call and
response shape the engine was built for, and the whole chart is `echo.chart.json`: 62 events, 25 of
them notes for the player, 50 seconds long at 96 BPM. A new set of rounds is a new chart and no
code.

`#pragma asset "echo.chart.json"` puts the chart inside the compiled game, so `echo.exe` runs on
its own. Run the source with `nvgt -I ../../include echo.nvgt` from the example's folder.

### What the checks cover

`tests/rhythm_selftest.nvgt` is 99 checks and needs no window and no keyboard. With an audio device
it is 99 of 99; with none it is 88 of 88 plus one SKIP line, so it is green on a CI runner:

- the clock's musical maths, beat crossing and the calibration offset;
- the metronome ticking off its own clock;
- judgment windows, scoring, combo, accuracy, holds that are held through and holds that are let go
  early, auto-miss, and the rank;
- the sequencer's ordering, one-shot firing and rewind;
- the grid DSL, cue roles, nested pattern flattening and the RHRE import;
- both chart loaders, on fixtures in `tests/fixtures/rhythm/`;
- the echo chart played through with simulated input at every note time: 25 of 25 perfect, no
  misses, accuracy 1, rank Superb; and the same chart with no input at all, which misses all 25;
- with an audio device: tone pools, a 120 BPM click track detected to within 3 BPM, its eight
  onsets, the silence trim landing where the clicks start, and trims and loops applied to a loaded
  sound.

### What is unproven

Nobody has heard this play. The machine that prepared it has no audio device: every tone, cue and
judgment was exercised with the audio going to a null device, and the game was run end to end with
a scripted player that pressed each note within 4 ms, in real time, for the full 50 seconds
(25 perfect, score 7500 of 7500, rank Superb). What that does not prove is what it sounds like:
whether the call tones are distinguishable at speed, whether the answer tone is loud enough over
them, and whether the speech announcements land before the pattern starts rather than over it.
Those need his ears, on Windows, with a sound card.

The keyboard path is also unproven here: the scripted run called `input()` directly, so the
`key_pressed` polling in `main()` has been compiled but not pressed.

### Four things to know before building on it

- **No audio device throws.** `sound.load_pcm` raises when the sound engine cannot start a device,
  so anything that builds tones at startup (`tone_pool`, `make_tones`) dies with a stack trace
  unless it is wrapped in `try`/`catch`. `examples/echo` wraps it and says which of the two
  problems it hit: a missing chart, or no audio device.
- **`count_in()` schedules negative beats.** On a clock that starts at 0 - which is every songless
  game, and a song-backed one too - all four count-in events are already past and fire together on
  the first `update()`. Verified: four events at -2000 to -500 ms, four fired at clock 0. Count in
  on positive beats instead, the way `echo.chart.json` does with its four clicks at beats 4 to 7.
- **`minigame.start()` does not reset the beatmap.** `seq.rewind()` and `cond.resync()` happen
  inside it, but the notes stay hit and the score stays spent, so a second round needs
  `mg.chart.reset()` first. `examples/echo` does that in its own `start()`.
- **The minigame plays one `sound` per cue.** `cue_def.snd` is a single sound, so a cue that
  repeats faster than its own length cuts itself off. The engine's `poly_sound` exists for exactly
  this but the minigame path does not use it; at 130 ms tones and at most half a beat apart, echo
  does not show it.
