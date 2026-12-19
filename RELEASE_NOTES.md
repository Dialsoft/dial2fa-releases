# DIAL2FA release notes

> Two-factor (authenticator app) login with an ANSI QR setup screen

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIAL2FA\DIAL2FA.RLN.

## v0.1 (2026-12-19) First test release

New
- Two-factor login with time-based codes (TOTP, RFC 6238) from any
  authenticator app: Google Authenticator, Microsoft Authenticator,
  Authy, 1Password, Aegis and others.
- Code prompt after the password and before the Top menu, using the
  BBS supplemental logon routine.
- Setup screen with a scannable QR code drawn in ANSI half blocks, plus
  the key typed out, fitting on one 80x24 screen. Callers without ANSI
  get the key and setup link as text.
- One-time backup codes (shown once, stored hashed).
- Wrong-code limit per logon, lockout after repeated failed logons,
  blocking reuse of a code, clock drift and clock offset settings.
- Grace logons before setup is forced for users who must use 2FA.
- Sysop functions on the module page: C = full screen settings screen
  (26 options), U = reset a user's 2FA, L = list 2FA users.
- Settings defaults in CNF; live settings from the sysop screen saved to
  DIAL2FA\DIAL2FA.CFG.
- Events written to the audit trail and DIAL2FA\DIAL2FA.LOG.
- All module data kept in its own folder, C:\BBSV10\DIAL2FA.
- Choice of a zip or a Windows installer (DIAL2FA-v0.1-Setup.exe) with
  uninstaller. Nothing else is installed on the machine.

Known limits
- Test release: not yet run on a live board.
- Only terminal (telnet/dial-up) logons ask for a code. FTP, POP3,
  NNTP and web logons do not yet.
- The PC clock must be right; keep Windows time sync on.
- Stored secrets are scrambled with DIAL2FA\DIAL2FA.KEY. Back up the
  whole DIAL2FA folder; without the key file nobody's 2FA works.
