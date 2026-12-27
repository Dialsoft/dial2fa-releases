# DIAL2FA release notes

> Two-factor (authenticator app) login with an ANSI QR setup screen
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIAL2FA\DIAL2FA.RLN.

## v1.1.1 (2026-12-27) Log on with a passkey

> A fingerprint, face or PIN instead of a typed code, over Telnet and SSH

- **New: passkeys (off until you turn them on).** Callers with two-factor login on
  press **K** in DIAL2FA and add a passkey, kept by their phone or computer. At the
  next logon the BBS shows a QR code and a link. They open it, use the fingerprint
  reader, and the logon goes on by itself. Any terminal will do: ANSI, RIP or plain.
- **To turn them on:** settings page 3 (**P**), set "Passkeys (key K)" to YES.
- **Codes keep working.** A code from the app or a backup code can be typed on the
  same screen, and if the passkey page can't be reached the usual code box comes up.
- **Guarded against tricks.** The page names the BBS, the User-ID and the caller's
  address. When phone and caller come from different addresses the page shows 4
  digits to type on the BBS (AWAY; ALWAYS asks every time). "This isn't me" stops
  the logon and can warn the owner by email.
- **The page is https://dialsoft.com/passkey/** (PKURL in CNF). The BBS calls out to it
  with HTTPS and checks the passkey itself. No port is opened on your side.
- **New file:** DIAL2FA\DIAL2FAP.DAT, made on first start. It holds public keys only.
- **Needs** GALTCPIP and GALDNS, which come with The Major BBS v10. The BBS loads
  them by itself.
- **Fixed:** the BBS could ask "(N)onstop, (Q)uit, or (C)ontinue?" before a DIAL2FA
  screen that came up by itself.

Tested on a real v10 test board over Telnet and SSH with a simulated passkey, but
not yet with a real phone, so try your own account first. With our SSH server
DIALSSH, passkeys need its CODEAT option on LOGON.

Your settings, codes and users stay as they are.

## v1.0.2 (2026-12-26) A lockout that ends is over

> After a lockout ends, one typing mistake no longer locks the account again

- **Fixed: locked again after one wrong code.** The count of failed logons stayed
  at the limit when a lockout ended, so the next failed logon locked the account
  for the full time again. The count now starts over once the lockout has ended,
  and it takes the number in **Lockout after** (5 by default) to lock it again.

Your settings, codes and users stay as they are.

## v1.0.1 (2026-12-26) Settings pages fixed, codes over SSH

> NEXT and BACK on the settings pages work, and DIALSSH can ask for the code

- **Fixed: the settings pages could freeze.** Choosing NEXT or BACK in the Exit
  field left the Sysop's line stuck until the call was ended (seen with v10 R34).
  Both now save the page and open the other one, as they should.
- **Works with DIALSSH**, our SSH server for encrypted connections. A caller's
  SSH program asks for the two-factor code right after the password, and the BBS
  doesn't ask a second time. File transfers with WinSCP ask for it too, so they
  are no way around DIAL2FA. Trusted connections, exemptions, lockouts, address
  bans, backup codes and warning emails count as at the logon, and each connection
  with a wrong code counts as one failed logon.
- If the Sysop's line drops on a settings page, a half-edited page is no longer
  saved.
- Pressing only ENTER on the setup screen no longer says "Not a match". The
  screen just asks again.
- The setup wizard's last page showed the reminder line and the closing sentence
  run together. They are apart again.

Your settings, codes and users stay as they are.

## v1.0.0 (2026-12-24) First release

> Two-factor login for The Major BBS v10: authenticator-app codes, a QR code right on the screen, and every option yours to set

DIAL2FA 1.0.0 is the first release for everyone.  It brings together all
the work done since 0.27 (first-time setup wizard, reminders and
grace period, RIP screens, the "Dialsoft 2FA" audit trail with switches)
and, new in this build, centered, symmetrical screens:

- Pages (Two-Factor Login, My Security, the setup wizard, dashboard, lists)
  and the QR setup window are centered on the 80-column screen, with the
  prompt under them lined up with the window's left edge.
- Logon notes (trusted connection, no code this time, reminders, grace
  period) are centered, with their titles centered in the border.
- Choosing Later in the setup offer now shows a small centered "Set Up
  Later" note instead of a plain line.
- The goodbye countdown line is centered under the goodbye window.
- The three settings screens are centered.  On page 1 the gap between
  the two columns is 2 characters narrower so the page fits centered.
- Pages open from their middle row outward.  Over a modem callers see
  the window grow open; on telnet it simply appears.  Nothing waits, so
  the BBS is never held up.
- RIP: page and note windows have the same margin on both sides, text
  is centered inside them, and window titles are centered, as in ANSI.
- DIAL2FA.MSG layout version 24 (new option NTLATER).  Setup merges your
  text edits as before.

## v0.29.3 (2026-12-24) Audit trail as Dialsoft 2FA, with switches

> Every DIAL2FA event in the audit trail, named "Dialsoft 2FA", with on/off switches for each kind

Audit trail
- **Entries now start with "Dialsoft 2FA"** (for example `Dialsoft 2FA
  LOCKOUT`), so they are easy to spot and search. Before, they started with
  "2FA".
- **Every operation is logged.** New entries: each code logon (`LOGON`,
  with the screens and language used), "Later" at the setup box (`LATER`),
  a connection made trusted (`TRUST`), and a right test code (`TEST`).
  Callers' changes, failures, lockouts, blocked addresses, sysop actions and
  module start were already there.
- **Switches:** "Log events to the audit trail" on settings page 1 turns
  them all off. Four new switches on settings page 3 turn off one kind each:
  logons, failures, caller changes, and sysop actions with module start. All
  are YES by default. Entries saying DIAL2FA is off or damaged (old
  DIAL2FA.MSG, damaged key file, settings page off) are always written,
  because they are the only sign of the trouble.
- Codes, backup codes and secret keys never appear in an entry. An entry
  names the caller, and the address for logons and blocks.
- The first-time setup wizard is logged as `WIZARD`. Before, it was logged
  as `SETUP`, which also sent the sysop a "two-factor login turned on" email
  by mistake.
- DIAL2FA.MSG layout version 23 (four new options). The installer merges
  the MSG as always.

## v0.29.2 (2026-12-24) RIPscrip screens and clean logon boxes

> RIP callers get RIPscrip windows with clickable choices everywhere, and every logon box leaves a clean screen

RIP callers
- **Every DIAL2FA page is now a RIPscrip window for RIP callers:** the module
  menu, My Security, Test, Turn Off, new backup codes, the "You're All Set!"
  page, the sysop pages and the first-time setup wizard. Before, only the
  logon boxes and the goodbye windows were RIP; the rest showed ANSI windows.
- **Menu choices are clickable.** Each "K  Label" choice has a frame around
  its key, and clicking it sends the key and ENTER, just like typing it.
- **Logon notes are RIP too** ("Trusted Connection", "No code this time" and
  the others): a window at the top of the screen, with the logon carrying on
  under it.
- The code box, the success and refusal boxes and the "Protect Your Account"
  box are wider, so a long line (the email line, "Press T to trust this
  connection for 30 days") no longer runs past the right edge.
- The settings screens (FSD) stay text, as FSD has no RIP version; DIAL2FA
  now clears any RIP window before opening them.
- **The code box is RIP for every RIP terminal.** DIAL2FA used to follow
  only the caller's BBS language, so a RIP terminal that the BBS still had
  on English/ANSI got the ANSI box. Now, if the terminal answered the BBS's
  RIP check when the call came in, DIAL2FA uses its RIP screens even if the
  BBS has not switched the language. The BBS's own screens are not changed.
- DIAL2FA.LOG now has a `LOGON` line for each code logon. It names the
  screens and the BBS language that logon used, and adds "RIP by vote" when
  the RIP check answer alone chose RIP.

Leaving the logon boxes
- **Pressing L (later) on the setup box, and every other way out of a logon
  box (code accepted, refused, setup skipped), now clears the screen.** RIP
  callers also lose the box's graphics and mouse areas. Before, the box
  stayed on screen and the BBS printed under or over it.
- "Clear the screen after the popup?" (POPCLS) now defaults to YES. Upgrades
  that never changed it get YES too.

## v0.29.1 (2026-12-24) First-time setup and reminder schedule

> Callers see nothing until the sysop finishes a short setup; reminders follow a schedule you choose

First-time setup
- **Callers see nothing of DIAL2FA until you finish a short setup.** On a new
  install there is no offer box, no reminder and no setup screen for callers.
  Callers who open the Two-Factor Login page are told it is coming soon.
- **A setup wizard asks four questions:** the name callers see in their
  authenticator app (it suggests your BBS title instead of "MyBBS"), whether
  2FA is optional or required, the grace period if it is required, and how
  often callers are reminded. A review page shows the answers, and nothing
  changes for callers until you press Y.
- The wizard opens when a sysop first visits the Two-Factor Login page. Until
  then, sysops get a "Waiting for You" note at logon, and the audit trail says
  `2FA WAITING FOR SETUP`. Press W on the module page to run it again at any
  time.
- **Upgrading boards keep working exactly as before.** A board with saved
  settings or with callers already using 2FA counts as set up, and the audit
  trail says `2FA SETUP KEPT`. Callers who already use 2FA are always asked
  for their code, even before the setup is done.
- The setup state is kept in the new file `DIAL2FA\DIAL2FA.SET`.

Reminders and grace period
- **Reminders on a schedule:** set how many times per week or per month a
  caller without 2FA sees the setup box (settings page 1, "Logon reminder",
  or the wizard). They are spread out evenly, so 2 per week means at most one
  every three and a half days. 0 keeps the old behavior, a reminder at every
  logon.
- **Grace period in days:** the grace period can now count calendar days from
  the first logon that showed the box, instead of logons. The box shows how
  many days are left, and on the last day it shows at every logon.
- New CNF options GRACEU, NAGTIMES and NAGPER. Their defaults (LOGONS, 0,
  WEEK) keep an upgraded board working as before.

Documentation
- The manual has a new chapter on every file DIAL2FA creates (where it is,
  what is in it, what happens if it is lost or damaged), and a disaster
  recovery chapter: a lost or damaged key file, a damaged database, a lost
  computer, a sysop who is locked out.

Fixed
- The status line on the Two-Factor Login page was cut off at the right edge.
- The install guide named the wrong zip file.

Testing
- The screen tour walks through the first-time setup in ANSI and plain text,
  the reminder schedule and a grace period in days, and now fails on any page
  line that would be cut off at the right edge.
- New logic checks cover the reminder spacing and the name check.
- DIAL2FA.MSG layout version 22 (the installer merges your old MSG).

## v0.28.1 (2026-12-24) New installer

> A new installer and uninstaller, with the Dialsoft logo animation

- Every build now has a revision number of its own, such as 0.28.1. The last
  number goes up with each build, and the file name, the setup and uninstall
  windows, Windows Settings, the program and these notes all show it.
- **New installer.** It checks your folder as you type, finds the version you have, and says what to do next when it is done. Your settings and data are kept, as before.
- **It notices a running BBS**, waits until you have shut it down, and never replaces files under it. That also holds for a silent installation (`/S`).
- **New uninstaller.** It lists what goes and what stays. Your data is only deleted when you tick the box and confirm it.
- **Listed in Windows Settings > Apps**, so you can remove it there too. For this, Setup now writes one registry entry.
- `DIALINST.LOG` in the DIAL2FA folder records what Setup did.
- The module itself has not changed.

## v0.27 (2026-12-22) Small corrections from a check against the v10 guides

> Small corrections; nothing changes on screen

Fixed
- DIAL2FA.MDF said the module uses one Btrieve file. It uses three
  (DIAL2FA.DAT, DIAL2FAX.DAT and DIAL2FAB.DAT).
- Three texts were handed to the BBS from read-only memory, which the v10 guide
  warns against. None was known to cause trouble.

Changed
- Every build now checks the source against the rules of the v10 Server
  Developer's Guide and the GSBL Programmer's Guide that led to these fixes,
  and the stand-in BBS used for testing enforces them too.

## v0.26 (2026-12-21) Code review: lockout gap closed, garbled screens fixed

> Full code review: closes a way around the account lockout and fixes screens that showed raw text such as %s

The whole module was reviewed line by line against the Developer's Guide.
Upgrading is recommended for every board.

Security
- Account lockout could be avoided: only a call that used up all its
  tries counted as a failed logon. Someone who knew a password could try
  two codes, hang up, call back and go on without ever locking the
  account or sending the warning email. Hanging up after a wrong code now
  counts as a failed logon, is logged, and sends the email.
- Wrong codes that get an address blocked now also count as a failed
  logon for the account.
- Wrong codes on the module page (test, turn off, new backup codes) now
  count toward the address guard, as they do at logon.
- The logon check always starts at the beginning, even if another module
  left its own state behind. If that state is changed halfway, the code
  is asked again instead of letting the caller in.
- With "Backup codes" set to NO, old backup codes were still accepted.
  They are refused now, and work again when you turn the option back on.
- "Never ban" entries match whole numbers: 203.0.113.5 no longer also
  protects 203.0.113.50 to 203.0.113.59.
- DIAL2FA.KEY is never replaced because another program (backup, virus
  scan) has it open. That could have ended everybody's 2FA for good.
  DIAL2FA waits up to 10 seconds for the file, then stops the BBS with a
  message. A damaged key file is kept as DIAL2FA.BAD.

Fixed screens
- The BBS keeps only one message text in memory at a time, and DIAL2FA
  sometimes used two at once. That garbled the sysop's reset page and the
  address guard list (raw %s and %d), left the explanation out of the
  "setup required" goodbye window, and showed plain-text callers "Set it
  up now" for both choices. Some security emails could be damaged too.
- With several callers logging on together, a wrong code could redraw the
  code field in the wrong place.
- The address guard list shows blocked addresses first, so watched ones
  cannot push a block off the page. C clears all old entries, not just 64.
- The dashboard's event list shows User-IDs with spaces in full.

Also changed
- Pressing just ENTER at the code prompt asks again and uses no try.
- Turning "Hold msgs" off while a code box is on screen no longer leaves
  that caller unable to receive pages.
- If the settings cannot be saved to disk, the sysop is told. The file is
  replaced only when the new one is complete.
- Upgrades: an edited text whose %s / %d placeholders do not fit the new
  release is replaced by the new text and listed by the installer.
- Install guide: removed a wrong upgrade step from the installer section.

Upgrade
- Run Setup.exe as usual. DIAL2FA.MSG has not changed (MSGVER 21).

Testing
- The test BBS now keeps one message text at a time like the real one,
  and has a test for each main bug above, checked to fail on v0.25.
- Not yet run on a live board.

## v0.25 (2026-12-21) Settings pages fixed and easier to page through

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

## v0.24 (2026-12-21) The polish release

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

## v0.23 (2026-12-21) Logon check never skips in silence

Fixed
- A caller with 2FA on could get in without a code and no word why. A
  sysop exemption (EXMKEY key, EXMCLS class, or the dashboard's exempt
  flag) or 2FA mode OFF skipped the code silently. Now the caller is
  told at logon ("no code asked this time, because ...") and the skip
  is written to the log as NOCODE.
- If another module's logon routine left its state behind, DIAL2FA
  could miss its own logon check. It now starts the check anyway.

New
- The module page shows a "This logon" line for users with 2FA on: code
  asked and accepted, or why no code was asked (exempt, trusted
  connection until a date, mode OFF), or a red warning if the logon
  check did not run at all.
- The trusted connection message says where to forget trusted
  connections (My Security, key M).

Upgrade
- DIAL2FA.MSG changed (MSGVER 19). Setup.exe merges it for you.

Testing
- A new test drives the logon decision through 96 combinations of mode,
  exempt key, exempt class, dashboard flag, trusted connection and lock
  for a user with 2FA on: each one asks for a code, refuses a locked
  user, or gives a reason. None may skip in silence.

## v0.22 (2026-12-21) Clearer messages for callers

Changed
- Refusals now explain why and what to do instead. "You cannot turn
  two-factor login off" says whether the sysop locked it on or 2FA is
  required for the caller (everyone, their class, sysops or their access
  level), and tells them how to get a new phone set up: email the reset
  address (RESETEML) when one is set, or ask the sysop.
- Also reworded: already set up (how to move to a new phone), not set up
  yet (how to start, which apps work), wrong code (newest code, phone
  clock), backup codes turned off, sysop-only choice, unknown choice,
  unknown User-ID in a sysop reset, and setup while the module is OFF.
- Code prompts have more personality and say exactly what they want:
  the security re-check ("Hold on a second!") and the "one quick check"
  before a change now ask for the 6- or 8-digit 2FA code from the
  authenticator app, and say that backup codes do not work there. The
  logon, setup, wrong-code and test prompts got the same friendly pass.
- Sysops see their extra keys (C U L F A P I) in the short "Choose"
  prompt, so the list key L no longer looks like a hidden choice.

Upgrade
- DIAL2FA.MSG changed (MSGVER 18). Setup.exe merges it for you.

## v0.21 (2026-12-21) North American English

Changed
- Every screen, setting, help line, the install guide and these notes
  now use North American English spelling (color, centered, canceled,
  gray, behavior, enrollment and so on).
- Includes the v0.20 sysop list of users with 2FA on (key L).

Upgrade
- DIAL2FA.MSG texts changed (layout unchanged, MSGVER 17). Setup.exe
  merges it for you; texts you edited yourself are kept as they are.

## v0.20 (2026-12-21) List of users with 2FA on

New
- Sysop key L now lists only the users who have two-factor login turned
  on, in User-ID order: the date they set it up, their last logon with a
  code, backup codes left, failed codes in a row and whether they are
  locked out. Locked users show in red.
- The footer counts the users with 2FA on and the other records (2FA
  off, exempt or reset) that are left out of the list.

Upgrade
- DIAL2FA.MSG changed (MSGVER 17). Setup.exe merges it for you, keeping
  your settings.

Testing
- New logic tests run the list against a stand-in data file: only users
  with 2FA on appear, dates and counts are right, locked users are red,
  a User-ID with no end byte is cut safely, and every line fits 77
  columns.

## v0.19 (2026-12-21) Crash fix: setup email

Fixed
- v0.18 could take the BBS down the moment a user finished setting up
  2FA ("OVERSIZED SPR() CALL"). The "2FA turned on" email was built
  with the BBS's spr(), which allows only 120 bytes; the email is
  longer. DIAL2FA now uses its own bounded formatter everywhere and
  never calls spr().
- Big screens (the QR window, the RIP drawing) are sent a row at a
  time, so the BBS output buffer never holds a whole screen.

Testing
- The tests now stand in for the BBS's spr() with its 120-byte rule
  (the v0.18 code fails them), a static check refuses any spr() call,
  and the QR screen test fails if more than 2 KB waits to be sent.

## v0.18 (2026-12-21) Setup window fixed

Fixed
- The v0.17 setup window broke on a real board: every row split in two
  and the QR code could not be scanned. Its rows were 79 columns plus a
  hidden screen-pause marker, and the BBS wraps any line that reaches
  the screen width. The window is now 76 columns wide, the marker sits
  at the start of the line, and every DIAL2FA line stays within 77
  columns. Popups can no longer be placed in column 80.
- RIP QR drawing is now off by default (RIP callers get the ANSI
  window) until it has been tried on a real RIP terminal; RIP lines are
  kept short and carry no control characters.

Testing
- The screen tests now model the BBS's own line wrap. They fail on the
  v0.17 code (every window row) and pass on v0.18.

Upgrade
- DIAL2FA.MSG layout version 16. The installer merges your old MSG.

## v0.17 (2026-12-21) Setup screen in a window

Fixed
- "Setup canceled" (and other lines) could be sent twice: the BBS
  keeps old text in its output buffer, so DIAL2FA now empties it after
  every send.
- The BBS's "(N)onstop, (Q)uit, or (C)ontinue?" prompt no longer cuts
  into any 2FA screen: every line resets the screen-pause counter.

New
- The setup screen clears and shows the QR code and the typed-out key
  in a framed ANSI window (popup frame style and colors, title in the
  top border), with the code prompt on the line under it. A wrong code
  draws the screen again instead of scrolling it.
- RIP callers get the QR code drawn with RIP graphics in a RIP window,
  with the steps and key beside it.
- The module menu, My Security, the dashboard, the backup codes and the
  "Setup canceled" message each start on a cleared screen.
- Settings page 3 options: QR setup in a window, drawn with RIP.
- The QR border is made thinner by itself when that lets the window
  fit; text beside a plain QR code is cut at column 79.

Testing
- New test: 780 setup screens (window, plain, RIP; many User-IDs,
  issuers, key lengths, borders, styles, frames) replayed on a virtual
  80x24 terminal and 640x350 RIP screen. All fit without scrolling or a
  screen pause, all RIP commands are valid, and every QR code decodes
  back to the exact setup link.

Upgrade
- DIAL2FA.MSG layout version 15. The installer merges your old MSG as
  usual; a zip install needs the MSG from this release.

## v0.16 (2026-12-20) My Security and re-check

New
- My Security page, key M on the module page: a user sees their 2FA
  status, set-up date, last logon with a code, backup codes left, wrong
  codes, this logon's address, recent addresses and trusted
  connections. F <number> forgets one trusted connection, A forgets all.
- Re-check: before the sysop functions (settings pages, ban list,
  dashboard, reset, list) and before forgetting trusted connections, a
  user with 2FA on types a fresh code unless they gave one within the
  set number of minutes (0 = every time). Three wrong codes refuse the
  action and count toward the address guard.
- Settings page 3 options: offer My Security, re-check on/off, re-check
  minutes. The menu shows the M line only when My Security is on.

Fixed
- The sysop part of the module menu could be cut short now that it has
  seven lines (bigger buffer).

Upgrade
- DIAL2FA.MSG layout version 14. The installer merges your old MSG as
  usual; a zip install needs the MSG from this release.

## v0.15 (2026-12-20) Sysop dashboard and access rules

New
- Sysop dashboard, key I on the module page: users seen, 2FA turned on
  with an adoption bar, exempt users, accounts locked out now, users low
  on backup codes, wrong codes, banned addresses, trusted connections
  and the latest events from DIAL2FA.LOG.
- One-line dashboard commands: R <user> resets 2FA, E <user> exempts a
  user (or ends it), K <user> unlocks an account.
- Settings page 3, key P: classes that must use 2FA, classes that are
  exempt, the "few backup codes" level, a logon reminder when a user is
  low on backup codes, and how many log lines the dashboard shows.
- 2FA can now be required by class as well as by mode, sysop status and
  key. Exempt (key, class or dashboard) always wins.
- An exemption set on the dashboard survives a reset or the user
  turning 2FA off.

Upgrade
- DIAL2FA.MSG layout version 13. The installer merges your old MSG as
  usual; a zip install needs the MSG from this release.

## v0.14 (2026-12-20) Address guard and ban list

New
- Address guard: wrong two-factor codes are counted per IP address. Too
  many within a time window ban the address. A banned address is
  disconnected the moment it connects, before the logon prompt, and
  anyone logging on from it is refused with an "Access denied" box.
- Settings page 2 options: guard on/off, wrong codes before a ban, the
  counting window in minutes, ban length (0 = until lifted), a never-ban
  list (127.0.0.1 by default; address beginnings like 192.168. work) and
  the User-ID emailed about each new ban.
- Sysop ban list, key A on the module page: shows every address with
  its ban, wrong codes and last User-ID tried. U <address> lifts a ban,
  A <address> bans by hand, C clears expired entries.
- Every ban and lift goes to the audit trail.
- New data file DIAL2FA\DIAL2FAB.DAT, created on first start.

Note
- Modules only see a logon after the password is accepted, so wrong
  passwords are not counted; the BBS's own password lockout covers those.

Tests
- 18 new logic checks: thresholds, counting window, expiry, bans until
  lifted, lifting, never-ban list, guard off, callers without an IP, the
  ban email and audit entry, and address syntax.

Changed
- MSG layout version 12 (the installer merges your CNF edits).
- Version shown in the audit trail: "DIAL2FA v0.14".

## v0.13 (2026-12-20) Trusted connections, last logon and security emails

New
- Settings page 2, "Security Features" (key F on the module page), with
  an on/off and options for every feature below. The setup offer box
  options moved there from CNF-only.
- Trusted connections: after a good code the success box offers "Press
  T to trust this connection for N days". From that IP address the code
  is then skipped until it expires (telnet callers only). Options: days
  (0 = off, the default), connections per user, whether sysops may use
  it. Turning 2FA off, new backup codes or a sysop reset forget them.
- "Last logon <time> from <IP>" in the success box, or as a line of
  text for logons without a box.
- Security emails to the user (in-BBS email): a logon from an IP
  address not seen recently, wrong codes typed at logon, and changes to
  their 2FA (on, off, new backup codes, sysop reset, backup code used,
  account locked). Each can be turned off; the From: name is a setting.
- New data file DIAL2FA\DIAL2FAX.DAT (logon history and trusted
  connections), created on first start.

Robustness
- The caller's IP address and the mail sender are looked up at run time
  (GALTCPIP.DLL, GALME.DLL); if either is missing the feature stays off
  and DIAL2FA still loads. The build checks our view of the BBS's
  TCP/IP channel table against its real size.
- New tests: 40 logic checks for trust (grant, expiry, limits, sysop
  rule), logon history and emails; the success box with last-logon and
  trust lines is part of the screen test; settings page 2 is checked
  against its field list.

Changed
- MSG layout version 11 (the installer merges your CNF edits).
- Version shown in the audit trail: "DIAL2FA v0.13".

## v0.12 (2026-12-20) Test suite, sources and credits

New
- Automatic test suite that runs on every build; nothing is packaged
  unless it all passes:
  - TOTP, HOTP, HMAC-SHA1, SHA-1 and Base32 against the official test
    vectors (RFC 6238, RFC 4226, RFC 2202, FIPS 180-4, RFC 4648).
  - 900 box drawings (code popup, success and refusal boxes, setup offer
    box) at every width, position and frame, proven to stay on screen.
  - Settings screen checked against its field list and buffer size (the
    v0.9 crash would now fail the build).
  - Every earlier DIAL2FA.MSG upgraded with DIALMRG, sysop edits kept.
  - CNF option defaults, RIP blocks, version numbers and credits checked.
- Install guide: new TESTING, SOURCES and CREDITS sections. Source files
  list the specifications they were written from.

Unchanged
- No change to how the module works. MSG layout version stays 10.
- Version shown in the audit trail: "DIAL2FA v0.12".

## v0.11 (2026-12-20) Setup offer box at logon

New
- Users who have not set up 2FA get a "Protect Your Account" box at
  logon, in ANSI (double frame, shadow, colored buttons) and in RIP
  (with clickable buttons). Two choices: "Set it up now" (S or ENTER)
  or "Later" (L). No typing is echoed over the box and messages are
  held off while it is up.
- OPTIONAL mode: the box replaces the plain logon reminder.
- REQUIRED mode: the box shows how many skips are left. When none are
  left, "Later" becomes "Log off" (G).
- "Set it up now" goes straight into the QR code setup. In OPTIONAL and
  skip modes the user can still type X there to skip for now.
- A blank line now goes before and after every box and the QR code so
  they stand clear of the text around them (option GFXLF).
- New CNF options (the settings screen is full): OFFER, OFFBG, OFFSBG,
  OFFLBG, OFFKEYS, GFXLF. Texts OFFTTL, OFFL1-3, OFFGRACE, OFFREQ,
  OFFSET, OFFLATER, OFFBYE, OFFHINT, OFFSTART and the RIP block OFFRIP.

Changed
- MSG layout version 10 (the installer merges your CNF edits).
- Version shown in the audit trail: "DIAL2FA v0.11".

## v0.10 (2026-12-20) Startup crash fix and crash hardening

Fixed
- v0.9 (and v0.8) could stop the BBS at startup with an access violation
  in fopen, or with "BTRIEVE CREATE ERROR 59". Cause: the list of fields
  for the settings screen had grown past its buffer and overwrote the
  data folder name in memory. The buffer is bigger now and can never be
  overrun.

Hardening
- Every string DIAL2FA builds (file paths, the QR link, the settings
  screen data, backup code checks) is now length-checked.
- If the settings screen field list ever doesn't fit, only the settings
  screen switches off (audit trail "2FA FSD SCREEN OFF"); the BBS and the
  logon check keep running.
- A DATADIR value that is too long or has characters Windows can't use
  falls back to DIAL2FA (audit trail "2FA BAD DATADIR").
- DIAL2FA.DAT is only created when it really isn't there, even if
  another program (a backup tool, say) has it locked.

Unchanged
- No new options: MSG layout version stays 9, your DIAL2FA.MSG edits
  and DIAL2FA.CFG settings carry over as they are.
- Version shown in the audit trail: "DIAL2FA v0.10".

## v0.9 (2026-12-19) Recovery email at the code prompt

New
- New option "Reset requests email" (settings screen and CNF option
  RESETEML). When set, the code prompt shows "Lost your device?  Email
  <address>" so users know how to ask for a 2FA reset, and the "Access
  denied" box shows it too. Leave it empty to show nothing.
- Works in every style: a line in the ANSI popup, the refusal box, the
  RIP popup and refusal box, and a short note above the plain prompt.
- Texts are editable in CNF (POPLOST, NOPLOST).

Changed
- Default popup width is now 52 so the email line fits. The popup grows
  by one line only when an email is set.
- Reminder: backup codes are accepted at the code prompt, in place of
  the app code.
- MSG layout version 9 (the installer merges your CNF edits).
- Version shown in the audit trail: "DIAL2FA v0.9".

## v0.8 (2026-12-19) Polished logon code entry

New
- Messages are held off while the code popup is up: pages and other
  users' messages cannot draw over the box (senders are told the user is
  busy). Normal delivery resumes as soon as the popup closes.
- Typing stays inside the code field: it cannot run past the field, and
  Backspace stops at its start. Optional masking shows the secret
  character (SECCHR, usually *) instead of digits.
- A wrong or reused code only refreshes the code field and the message
  line inside the box; the popup is not drawn again.
- "Authentication complete" box after the right code (shows the user-ID,
  or how many backup codes are left), waiting for any key by default.
- "Access denied" box for too many wrong codes and for locked accounts.
- RIP versions of the success and refusal boxes (POPRIPOK, POPRIPNO).
- 6 new options on the settings screen and in CNF: hold messages, mask
  the code, success box on/off, wait for a key or not, success box and
  refusal box colors. 9 new editable texts in CNF (box titles and lines).

Changed
- MSG layout version 8. The installer merges your CNF edits as before.
- Version shown in the audit trail: "DIAL2FA v0.8".

## v0.7 (2026-12-19) Upgrade crash fix

Fixed
- v0.6 stopped the BBS at startup when installed over v0.5 ("ERROR IN
  YES/NO OPTION 32 IN DIAL2FA.MCV"). The installer kept the old
  DIAL2FA.MSG, whose options are numbered differently from the ones the
  new DLL reads. The installer now installs the matching DIAL2FA.MSG
  and merges your edits into it (see New), saves the old one in
  DIAL2FA\BACKUP, and deletes DIAL2FA.MCV so the BBS rebuilds it.
- If the DLL and DIAL2FA.MSG ever do not match, DIAL2FA no longer stops
  the BBS: it stays off and writes "2FA OLD DIAL2FA.MSG" to the audit
  trail. The MSG now carries a layout version (MSGVER) for this check.

New
- MSG merge on upgrade (DIAL2FA\DIALMRG.EXE, same rules as
  Galacticomm's merge1 used by INSTALL and WGSMUP): the new release's
  layout and options, with the text of every option you edited in CNF
  kept. Options you never edited get the new default, so text fixes
  reach your board. The installer runs it for you; zip users can run it
  by hand (see the install guide).

Changed
- Zip install: delete C:\BBSV10\DIAL2FA.MCV before unzipping an upgrade.
- Version shown in the audit trail: "DIAL2FA v0.7".

## v0.6 (2026-12-19) Logon code popup, RIP popup

New
- The logon code prompt is a popup box drawn over the screen for ANSI
  callers, with a title bar, the code field in its own colors, a message
  line for wrong or reused codes, and an optional shadow.
- 13 new sysop options (settings screen and CNF): popup on/off, frame
  style (SINGLE, DOUBLE, BLOCK), shadow, clear screen afterwards, row,
  column, width, frame / text / background colors, code field colors,
  and the title.
- RIPscrip popup for RIP callers. The MSG file now has an English/RIP
  language column; the RIP popup is the English/RIP version of the POPRIP
  text block, so sysops can redesign it in RIPaint. Callers in other
  languages, or when no RIP language is defined, get the ANSI popup.
- Non-ANSI callers still get the plain one-line prompt.

Changed
- Setup screen: the typed-out key now says "Both lines are ONE key", and
  both lines are the same bright white.
- Install guide: if the offline Menu Tree editor does not list the
  module, add the page with Menu Magician while the BBS is running.
- Version shown in the audit trail: "DIAL2FA v0.6".

## v0.5 (2026-12-19) Shows in the Menu Tree pick list

Fixed
- Menu Tree pick list: the MDF no longer has the UNCONDITIONAL line.
  That line was the only real difference from DIALCHAT.MDF, which does
  appear in the pick list. The MDF now matches DIALCHAT.MDF field by
  field.

Changed
- The BBS now loads DIAL2FA only while a Menu Tree module page uses it.
  Add the page (see the install guide). If the page is removed, the
  logon code check stops too.
- Version shown in the audit trail: "DIAL2FA v0.5".

## v0.4 (2026-12-19) Easier to find in the Menu Tree

Changed
- Module name is now "DIAL2FA Two-Factor Login" (was "Two-Factor Login
  (DIAL)"). The Menu Tree module pick list is sorted by this name, so the
  module now sits with your other DIAL modules instead of under T.
- Version shown in the audit trail: "DIAL2FA v0.4".

Checked
- The build was compared against the SDK's Visual C++ settings (8 byte
  struct alignment, unsigned chars, C calling convention). The module
  block and the BBS structures DIAL2FA uses lay out the same way.

## v0.3 (2026-12-19) Audit trail hardening

Fixed
- DIAL2FA's audit trail entries are now always cut to the sizes the
  BBS allows (32 character summary, 63 character detail). Before, a long
  user ID plus message could go past that limit.
- Shutdown closes the DIAL2FA files only once and only if they were
  opened.

About the crash on shutdown seen with v0.2
- That crash is in the BBS's own audit trail code (memcpy in _shocst),
  the same one that crashed this board 42 times before (since July 2025),
  including 9:51 AM on 2026-12-19 before DIAL2FA was installed. No
  DIAL2FA code is on the crash's call stack. v0.3 makes sure DIAL2FA
  never hands the audit trail an oversized entry.

Changed
- The "2FA MODULE LOADED" audit entry is shorter (version and mode).
- Version shown in the audit trail: "DIAL2FA v0.3".

## v0.2 (2026-12-19) Startup crash fix

Fixed
- The BBS crashed at startup while loading DIAL2FA (exception at
  800002CD), so the module never registered and did not appear in the
  Menu Tree pick list. Cause: the v0.1 DLL was linked so that none of
  its calls into WGSERVER.EXE were connected. v0.2 is linked with a
  different linker, and every release build is now checked for this
  before it ships.

Changed
- DLL loads at its own base address (63C00000) instead of 10000000,
  which WBTRV32.DLL already uses.
- Version shown in the audit trail: "DIAL2FA v0.2".

Known limits
- Test release: not yet confirmed on a live board.
- Do not use v0.1; it crashes the BBS at startup.

## v0.1 (2026-12-19) First test release (BROKEN: crashes at startup, use v0.2)

New
- Two-factor login with time-based codes (TOTP, RFC 6238) from any
  authenticator app: Google Authenticator, Microsoft Authenticator,
  Authy, 1Password, Aegis and others.
- Code prompt after the password and before the Top menu, using the
  BBS supplemental logon routine.
- Setup screen with a scannable QR code drawn in ANSI half blocks, plus
  the key typed out, fitting on one 80x24 screen. Callers without ANSI
  get the key and setup link as text.
- One-time backup codes (shown once, stored hashed).
- Wrong-code limit per logon, lockout after repeated failed logons,
  blocking reuse of a code, clock drift and clock offset settings.
- Grace logons before setup is forced for users who must use 2FA.
- Sysop functions on the module page: C = full screen settings screen
  (26 options), U = reset a user's 2FA, L = list 2FA users.
- Settings defaults in CNF; live settings from the sysop screen saved to
  DIAL2FA\DIAL2FA.CFG.
- Events written to the audit trail and DIAL2FA\DIAL2FA.LOG.
- All module data kept in its own folder, C:\BBSV10\DIAL2FA.
- Choice of a zip or a Windows installer (DIAL2FA-v0.1-Setup.exe) with
  uninstaller. Nothing else is installed on the machine.

Known limits
- Test release: not yet run on a live board.
- Only terminal (telnet/dial-up) logons ask for a code. FTP, POP3,
  NNTP and web logons do not yet.
- The PC clock must be right; keep Windows time sync on.
- Stored secrets are scrambled with DIAL2FA\DIAL2FA.KEY. Back up the
  whole DIAL2FA folder; without the key file nobody's 2FA works.
