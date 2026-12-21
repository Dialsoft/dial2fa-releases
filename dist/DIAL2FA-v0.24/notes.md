
> Every screen redone: framed pages, guided steps, goodbye windows, plain text and RIP on par

A full pass over every screen a caller or sysop sees, checked screen by
screen in a new screen tour that runs the real module.

Callers
- Every DIAL2FA page is a cleared, framed window with a title that says
  where you are, text that says what to do and what happens next, and a
  one-line prompt under it. Messages ("That code did not match", "Forgot
  connection 2") show inside the page instead of scrolling above it.
- Setup: the QR window always fits on the screen. The prompt says what X
  does here (cancels, skips for now, or logs off). Callers without a QR
  code get a guided setup page with numbered steps, the key and the link.
- "You're All Set!" page after setup: what changes from now on, the
  backup codes in two numbered columns and what they are for.
- Test, turn off, new backup codes and the security re-check each get
  their own page explaining why a code is asked. Three tries before
  going back, and backup codes are never asked where they do not work.
- Logon popup and "Code Accepted" box are roomier and easier to read;
  the box says which key trusts the connection and which continues.
- Trusted logons, exemptions, the setup tip and "skips left" are shown
  in small framed note boxes.
- "Later" in the setup offer now says where to find setup again. The
  last skip in required mode says so ("Last chance").
- Plain-text callers get the setup offer, a guided logon prompt and the
  trust question too, so nothing is ANSI-only.
- New backup codes say that trusted connections were forgotten too.
- Whenever DIAL2FA hangs up on a caller, it first clears the screen and
  shows a goodbye window: what happened, why, how long it lasts, what to
  do next and the reset email. ANSI, RIP and plain versions. BYESEC
  (default 20 seconds, settings page 3) gives time to read it.

Sysops
- Module menu, My Security, dashboard, user list and address guard are
  framed pages; long lists stop at 12 rows with a "more" note.
- Reset (key U) has its own page: what a reset does, then the user's
  status before you confirm.
- Settings page 3 regrouped ("Access Rules & Screens"); new option
  PAGEBG sets the page background color (default blue). Dark text colors
  are brightened automatically on colored pages.

Upgrade
- DIAL2FA.MSG changed (MSGVER 20, new options BYESEC and PAGEBG, many
  new and reworded texts). Setup.exe merges it for you and keeps your
  edits.

Testing
- New screen tour (tests/sim): compiles the real DIAL2FA.C against a
  stand-in BBS and walks 122 screens (first logon, setup, wrong codes,
  backup codes, trusted logons, lockout, blocked address, required
  setup, exemption, menu, My Security, re-check, all sysop pages) in
  ANSI, plain text and RIP. Every screen is checked for column-80
  wrapping (counted the way the BBS counts), "more?" paging and
  oversized output. Runs with every build.
- Static tests check that every hang-up goes through the goodbye
  window and every goodbye text fits it.

