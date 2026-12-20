New
- Settings page 2, "Security Features" (key F on the module page), with
  an on/off and options for every feature below. The setup offer box
  options moved there from CNF-only.
- Trusted connections: after a good code the success box offers "Press
  T to trust this connection for N days". From that IP address the code
  is then skipped until it expires (telnet callers only). Options: days
  (0 = off, the default), connections per user, whether sysops may use
  it. Turning 2FA off, new backup codes or a sysop reset forget them.
- "Last logon <time> from <IP>" in the success box, or as a line of
  text for logons without a box.
- Security emails to the user (in-BBS email): a logon from an IP
  address not seen recently, wrong codes typed at logon, and changes to
  their 2FA (on, off, new backup codes, sysop reset, backup code used,
  account locked). Each can be turned off; the From: name is a setting.
- New data file DIAL2FA\DIAL2FAX.DAT (logon history and trusted
  connections), created on first start.

Robustness
- The caller's IP address and the mail sender are looked up at run time
  (GALTCPIP.DLL, GALME.DLL); if either is missing the feature stays off
  and DIAL2FA still loads. The build checks our view of the BBS's
  TCP/IP channel table against its real size.
- New tests: 40 logic checks for trust (grant, expiry, limits, sysop
  rule), logon history and emails; the success box with last-logon and
  trust lines is part of the screen test; settings page 2 is checked
  against its field list.

Changed
- MSG layout version 11 (the installer merges your CNF edits).
- Version shown in the audit trail: "DIAL2FA v0.13".

By Marc (Dialsoft) and Claude (Anthropic AI).
