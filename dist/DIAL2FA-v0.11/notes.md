New
- Users who have not set up 2FA get a "Protect Your Account" box at
  logon, in ANSI (double frame, shadow, coloured buttons) and in RIP
  (with clickable buttons). Two choices: "Set it up now" (S or ENTER)
  or "Later" (L). No typing is echoed over the box and messages are
  held off while it is up.
- OPTIONAL mode: the box replaces the plain logon reminder.
- REQUIRED mode: the box shows how many skips are left. When none are
  left, "Later" becomes "Log off" (G).
- "Set it up now" goes straight into the QR code setup. In OPTIONAL and
  skip modes the user can still type X there to skip for now.
- A blank line now goes before and after every box and the QR code so
  they stand clear of the text around them (option GFXLF).
- New CNF options (the settings screen is full): OFFER, OFFBG, OFFSBG,
  OFFLBG, OFFKEYS, GFXLF. Texts OFFTTL, OFFL1-3, OFFGRACE, OFFREQ,
  OFFSET, OFFLATER, OFFBYE, OFFHINT, OFFSTART and the RIP block OFFRIP.

Changed
- MSG layout version 10 (the installer merges your CNF edits).
- Version shown in the audit trail: "DIAL2FA v0.11".
