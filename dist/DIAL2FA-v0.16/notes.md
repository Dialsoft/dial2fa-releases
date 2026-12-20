
New
- My Security page, key M on the module page: a user sees their 2FA
  status, set-up date, last logon with a code, backup codes left, wrong
  codes, this logon's address, recent addresses and trusted
  connections. F <number> forgets one trusted connection, A forgets all.
- Re-check: before the sysop functions (settings pages, ban list,
  dashboard, reset, list) and before forgetting trusted connections, a
  user with 2FA on types a fresh code unless they gave one within the
  set number of minutes (0 = every time). Three wrong codes refuse the
  action and count toward the address guard.
- Settings page 3 options: offer My Security, re-check on/off, re-check
  minutes. The menu shows the M line only when My Security is on.

Fixed
- The sysop part of the module menu could be cut short now that it has
  seven lines (bigger buffer).

Upgrade
- DIAL2FA.MSG layout version 14. The installer merges your old MSG as
  usual; a zip install needs the MSG from this release.


By Marc (Dialsoft) and Claude (Anthropic AI).
