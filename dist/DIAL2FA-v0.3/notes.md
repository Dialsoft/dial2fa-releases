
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

