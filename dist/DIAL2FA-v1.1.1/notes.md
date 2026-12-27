
> A fingerprint, face or PIN instead of a typed code, over Telnet and SSH

- **New: passkeys (off until you turn them on).** Callers with two-factor login on
  press **K** in DIAL2FA and add a passkey, kept by their phone or computer. At the
  next logon the BBS shows a QR code and a link. They open it, use the fingerprint
  reader, and the logon goes on by itself. Any terminal will do: ANSI, RIP or plain.
- **To turn them on:** settings page 3 (**P**), set "Passkeys (key K)" to YES.
- **Codes keep working.** A code from the app or a backup code can be typed on the
  same screen, and if the passkey page can't be reached the usual code box comes up.
- **Guarded against tricks.** The page names the BBS, the User-ID and the caller's
  address. When phone and caller come from different addresses the page shows 4
  digits to type on the BBS (AWAY; ALWAYS asks every time). "This isn't me" stops
  the logon and can warn the owner by email.
- **The page is https://dialsoft.com/passkey/** (PKURL in CNF). The BBS calls out to it
  with HTTPS and checks the passkey itself. No port is opened on your side.
- **New file:** DIAL2FA\DIAL2FAP.DAT, made on first start. It holds public keys only.
- **Needs** GALTCPIP and GALDNS, which come with The Major BBS v10. The BBS loads
  them by itself.
- **Fixed:** the BBS could ask "(N)onstop, (Q)uit, or (C)ontinue?" before a DIAL2FA
  screen that came up by itself.

Tested on a real v10 test board over Telnet and SSH with a simulated passkey, but
not yet with a real phone, so try your own account first. With our SSH server
DIALSSH, passkeys need its CODEAT option on LOGON.

Your settings, codes and users stay as they are.

