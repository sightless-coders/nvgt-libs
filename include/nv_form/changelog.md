Added some new experimental features: an suggestion manager, context menu and table.

Fixes Control V crashing the script when the clipboard is empty.
Fixes paste no longer ignoring read-only fields.
Fixes the cursor landing out of range after deleting an item from a list.
Fixes the same list-cursor crash in the switch control.
Fixes the table's column cursor running past the last header.
Fixes a crash when pressing Shift Down, Shift Up, then Shift Down again at the end of a multiline field.
Fixes overwrite mode not moving the cursor as you type.
Fixes max length counting bytes instead of characters, which could cut accented characters in half.
Fixes inconsistent column handling when setting a line, which could move your cursor backwards after pressing Enter.
Fixes blacklisting one accented character accidentally blocking unrelated characters that share the same byte.
Fixes the disallowed characters setting adding to the block list instead of replacing it.
Fixes the dedicated paste key not respecting the paste permission flag.
Fixes copy and cut speaking the text in password fields.
Fixes Shift Enter being swallowed on single line fields, which stopped the form's main button from firing.
Fixes a second event listener silently replacing the first instead of adding to it.
Fixes pasting text not refreshing the suggestion list.
Fixes deleting text not refreshing the suggestion list.
Fixes a reused form incorrectly reporting a control as focused.
Fixes the context menu opening on top of itself.
