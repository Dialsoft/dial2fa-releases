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

By Marc (Dialsoft) and Claude (Anthropic AI).
