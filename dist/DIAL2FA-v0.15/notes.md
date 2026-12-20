
New
- Sysop dashboard, key I on the module page: users seen, 2FA turned on
  with an adoption bar, exempt users, accounts locked out now, users low
  on backup codes, wrong codes, banned addresses, trusted connections
  and the latest events from DIAL2FA.LOG.
- One-line dashboard commands: R <user> resets 2FA, E <user> exempts a
  user (or ends it), K <user> unlocks an account.
- Settings page 3, key P: classes that must use 2FA, classes that are
  exempt, the "few backup codes" level, a logon reminder when a user is
  low on backup codes, and how many log lines the dashboard shows.
- 2FA can now be required by class as well as by mode, sysop status and
  key. Exempt (key, class or dashboard) always wins.
- An exemption set on the dashboard survives a reset or the user
  turning 2FA off.

Upgrade
- DIAL2FA.MSG layout version 13. The installer merges your old MSG as
  usual; a zip install needs the MSG from this release.


By Marc (Dialsoft) and Claude (Anthropic AI).
