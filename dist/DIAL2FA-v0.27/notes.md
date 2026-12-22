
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

