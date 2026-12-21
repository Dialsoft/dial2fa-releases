
Changed
- Refusals now explain why and what to do instead. "You cannot turn
  two-factor login off" says whether the sysop locked it on or 2FA is
  required for the caller (everyone, their class, sysops or their access
  level), and tells them how to get a new phone set up: email the reset
  address (RESETEML) when one is set, or ask the sysop.
- Also reworded: already set up (how to move to a new phone), not set up
  yet (how to start, which apps work), wrong code (newest code, phone
  clock), backup codes turned off, sysop-only choice, unknown choice,
  unknown User-ID in a sysop reset, and setup while the module is OFF.
- Code prompts have more personality and say exactly what they want:
  the security re-check ("Hold on a second!") and the "one quick check"
  before a change now ask for the 6- or 8-digit 2FA code from the
  authenticator app, and say that backup codes do not work there. The
  logon, setup, wrong-code and test prompts got the same friendly pass.
- Sysops see their extra keys (C U L F A P I) in the short "Choose"
  prompt, so the list key L no longer looks like a hidden choice.

Upgrade
- DIAL2FA.MSG changed (MSGVER 18). Setup.exe merges it for you.

