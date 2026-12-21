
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


By Marc (Dialsoft) and Claude (Anthropic AI).
