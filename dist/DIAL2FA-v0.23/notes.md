
Fixed
- A caller with 2FA on could get in without a code and no word why. A
  sysop exemption (EXMKEY key, EXMCLS class, or the dashboard's exempt
  flag) or 2FA mode OFF skipped the code silently. Now the caller is
  told at logon ("no code asked this time, because ...") and the skip
  is written to the log as NOCODE.
- If another module's logon routine left its state behind, DIAL2FA
  could miss its own logon check. It now starts the check anyway.

New
- The module page shows a "This logon" line for users with 2FA on: code
  asked and accepted, or why no code was asked (exempt, trusted
  connection until a date, mode OFF), or a red warning if the logon
  check did not run at all.
- The trusted connection message says where to forget trusted
  connections (My Security, key M).

Upgrade
- DIAL2FA.MSG changed (MSGVER 19). Setup.exe merges it for you.

Testing
- A new test drives the logon decision through 96 combinations of mode,
  exempt key, exempt class, dashboard flag, trusted connection and lock
  for a user with 2FA on: each one asks for a code, refuses a locked
  user, or gives a reason. None may skip in silence.

