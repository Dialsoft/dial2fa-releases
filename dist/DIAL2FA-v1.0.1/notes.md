
> NEXT and BACK on the settings pages work, and DIALSSH can ask for the code

- **Fixed: the settings pages could freeze.** Choosing NEXT or BACK in the Exit
  field left the Sysop's line stuck until the call was ended (seen with v10 R34).
  Both now save the page and open the other one, as they should.
- **Works with DIALSSH**, our SSH server for encrypted connections. A caller's
  SSH program asks for the two-factor code right after the password, and the BBS
  doesn't ask a second time. File transfers with WinSCP ask for it too, so they
  are no way around DIAL2FA. Trusted connections, exemptions, lockouts, address
  bans, backup codes and warning emails count as at the logon, and each connection
  with a wrong code counts as one failed logon.
- If the Sysop's line drops on a settings page, a half-edited page is no longer
  saved.
- Pressing only ENTER on the setup screen no longer says "Not a match". The
  screen just asks again.
- The setup wizard's last page showed the reminder line and the closing sentence
  run together. They are apart again.

Your settings, codes and users stay as they are.

