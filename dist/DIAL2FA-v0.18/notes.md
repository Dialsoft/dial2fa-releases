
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


By Marc (Dialsoft) and Claude (Anthropic AI).
