Fixed
- v0.9 (and v0.8) could stop the BBS at startup with an access violation
  in fopen, or with "BTRIEVE CREATE ERROR 59". Cause: the list of fields
  for the settings screen had grown past its buffer and overwrote the
  data folder name in memory. The buffer is bigger now and can never be
  overrun.

Hardening
- Every string DIAL2FA builds (file paths, the QR link, the settings
  screen data, backup code checks) is now length-checked.
- If the settings screen field list ever doesn't fit, only the settings
  screen switches off (audit trail "2FA FSD SCREEN OFF"); the BBS and the
  logon check keep running.
- A DATADIR value that is too long or has characters Windows can't use
  falls back to DIAL2FA (audit trail "2FA BAD DATADIR").
- DIAL2FA.DAT is only created when it really isn't there, even if
  another program (a backup tool, say) has it locked.

Unchanged
- No new options: MSG layout version stays 9, your DIAL2FA.MSG edits
  and DIAL2FA.CFG settings carry over as they are.
- Version shown in the audit trail: "DIAL2FA v0.10".
