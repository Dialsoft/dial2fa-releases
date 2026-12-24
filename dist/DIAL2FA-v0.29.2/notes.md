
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

