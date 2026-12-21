
Fixed
- "Setup cancelled" (and other lines) could be sent twice: the BBS
  keeps old text in its output buffer, so DIAL2FA now empties it after
  every send.
- The BBS's "(N)onstop, (Q)uit, or (C)ontinue?" prompt no longer cuts
  into any 2FA screen: every line resets the screen-pause counter.

New
- The setup screen clears and shows the QR code and the typed-out key
  in a framed ANSI window (popup frame style and colours, title in the
  top border), with the code prompt on the line under it. A wrong code
  draws the screen again instead of scrolling it.
- RIP callers get the QR code drawn with RIP graphics in a RIP window,
  with the steps and key beside it.
- The module menu, My Security, the dashboard, the backup codes and the
  "Setup cancelled" message each start on a cleared screen.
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


By Marc (Dialsoft) and Claude (Anthropic AI).
