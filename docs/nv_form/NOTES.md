# nv_form: what to know before you use it

Ivan Soto's library is carried here unmodified. This page holds what was found while checking it
against NVGT 0.90.0-dev (built 15 December 2026), so that the next person does not spend an hour on
it. The library itself was not changed to make any of this nicer.

## `get_selections()` is a property that only compiles with parentheses

`nv_form_list_box::get_selections` is declared as

```
nv_form_list_item@[] get_selections() const property
```

and in this build the property form does not compile. `list.get_selections` fails with "Can't
implicitly convert from 'nv_form_list_box' to 'nv_form_list_item@[]&'"; `list.get_selections()` is
what works. That is worth knowing because the failure names the list box, not the property, so it
reads as if the variable were the wrong type.

Left alone because it is Ivan's source, not a doc page: the call form works, no caller can be using
the property form, and rewriting a class declaration to make one call shape compile is a change to
the library. If it is ever changed, changing the declaration to a plain method (`... get_selections()
const`) is the smallest edit, and then only the call form works, which is what every caller already
has to write.

## The shortcut parser is `parse_nv_shortcut`

The documentation page for it was named `nv_parse_shortcut.md` and titled `nv_parse_shortcut`; the
function is `parse_nv_shortcut`. The page has been renamed and its title corrected, which is a fix to
a page rather than to the code. The signature line in the page was already right.

Values are plus separated, with `Ctrl`, `Shift` and `Alt` for the modifiers and a star and a count
for a multi tap: `parse_nv_shortcut("Ctrl+Shift+A")` and `parse_nv_shortcut("Ctrl+A*2")`.

## A window has to exist before a control can be added

`add_control()` refuses to work while the form is not active, so `create_window()` comes first and
the `add_*` helpers return null before it. `create_window(title, change_screen_title, say_dialog,
silent)` with the second and fourth arguments false and true opens the form without showing a window
or speaking, which is how `tests/nv_form_selftest.nvgt` reaches the control list on a machine with no
display. That is also why the selftest can run in CI.

## The progress bar's update tone needs an audio device

`set_value()` on a progress bar speaks and beeps unless `speak_progress_updates` and
`beep_progress_updates` are turned off, and the beep builds a `tone_synth` and writes a sound. On a
machine with no audio device that throws "failed to initialize sound engine device", so the selftest
turns both flags off for its value checks and reports the tone itself as a skip with the reason.
