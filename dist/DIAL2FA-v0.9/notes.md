
New
- New option "Reset requests email" (settings screen and CNF option
  RESETEML). When set, the code prompt shows "Lost your device?  Email
  <address>" so users know how to ask for a 2FA reset, and the "Access
  denied" box shows it too. Leave it empty to show nothing.
- Works in every style: a line in the ANSI popup, the refusal box, the
  RIP popup and refusal box, and a short note above the plain prompt.
- Texts are editable in CNF (POPLOST, NOPLOST).

Changed
- Default popup width is now 52 so the email line fits. The popup grows
  by one line only when an email is set.
- Reminder: backup codes are accepted at the code prompt, in place of
  the app code.
- MSG layout version 9 (the installer merges your CNF edits).
- Version shown in the audit trail: "DIAL2FA v0.9".

