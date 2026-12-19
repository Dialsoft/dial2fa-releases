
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

