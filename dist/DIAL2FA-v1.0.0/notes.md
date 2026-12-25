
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

