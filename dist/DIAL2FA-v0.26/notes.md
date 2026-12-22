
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

