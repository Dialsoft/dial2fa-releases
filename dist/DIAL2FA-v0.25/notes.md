
> Fixes the "60" in the Exit field and shifted values on settings pages 2 and 3; adds NEXT/BACK page turning

Fixed
- Settings pages 2 and 3 had five one-character color and number fields.
  The BBS full-screen editor treats a single $ as plain text, not a
  field, so every value after them landed one or more boxes too early:
  the Exit field showed "60" (an Address Guard value) on page 2 and "1"
  on page 3, and saving those pages could store values in the wrong
  settings. Those fields are now two characters wide.
  **After upgrading, open settings pages 2 and 3 once and check the
  values** (box colors, Max per user, Address Guard, page background).
- DIAL2FA now counts the fields on each settings page when it opens it.
  If the screen and the field list ever disagree, the page stays closed
  with a message instead of saving anything into the wrong settings.

Settings screens
- Every page title shows "Page X of 3" and its name.
- The Exit field follows the stock Worldgroup editor convention: SPACE
  picks SAVE, EDIT or QUIT. New choices NEXT and BACK save the page and
  open the next or previous settings page directly.

Testing
- New checks fail the build on any lone ? $ or # in a settings template
  and on any page whose field count does not match its field list.
- The screen tour now pages through all three settings pages with NEXT
  and BACK and flags any template/field-list mismatch.
- DIAL2FA.MSG layout version 21 (the installer merges your old MSG).

