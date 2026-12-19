
Fixed
- Menu Tree pick list: the MDF no longer has the UNCONDITIONAL line.
  That line was the only real difference from DIALCHAT.MDF, which does
  appear in the pick list. The MDF now matches DIALCHAT.MDF field by
  field.

Changed
- The BBS now loads DIAL2FA only while a Menu Tree module page uses it.
  Add the page (see the install guide). If the page is removed, the
  logon code check stops too.
- Version shown in the audit trail: "DIAL2FA v0.5".

