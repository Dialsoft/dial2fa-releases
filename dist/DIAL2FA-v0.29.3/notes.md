
> Every DIAL2FA event in the audit trail, named "Dialsoft 2FA", with on/off switches for each kind

Audit trail
- **Entries now start with "Dialsoft 2FA"** (for example `Dialsoft 2FA
  LOCKOUT`), so they are easy to spot and search. Before, they started with
  "2FA".
- **Every operation is logged.** New entries: each code logon (`LOGON`,
  with the screens and language used), "Later" at the setup box (`LATER`),
  a connection made trusted (`TRUST`), and a right test code (`TEST`).
  Callers' changes, failures, lockouts, blocked addresses, sysop actions and
  module start were already there.
- **Switches:** "Log events to the audit trail" on settings page 1 turns
  them all off. Four new switches on settings page 3 turn off one kind each:
  logons, failures, caller changes, and sysop actions with module start. All
  are YES by default. Entries saying DIAL2FA is off or damaged (old
  DIAL2FA.MSG, damaged key file, settings page off) are always written,
  because they are the only sign of the trouble.
- Codes, backup codes and secret keys never appear in an entry. An entry
  names the caller, and the address for logons and blocks.
- The first-time setup wizard is logged as `WIZARD`. Before, it was logged
  as `SETUP`, which also sent the sysop a "two-factor login turned on" email
  by mistake.
- DIAL2FA.MSG layout version 23 (four new options). The installer merges
  the MSG as always.

