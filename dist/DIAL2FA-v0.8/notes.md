
New
- Messages are held off while the code popup is up: pages and other
  users' messages cannot draw over the box (senders are told the user is
  busy). Normal delivery resumes as soon as the popup closes.
- Typing stays inside the code field: it cannot run past the field, and
  Backspace stops at its start. Optional masking shows the secret
  character (SECCHR, usually *) instead of digits.
- A wrong or reused code only refreshes the code field and the message
  line inside the box; the popup is not drawn again.
- "Authentication complete" box after the right code (shows the user-ID,
  or how many backup codes are left), waiting for any key by default.
- "Access denied" box for too many wrong codes and for locked accounts.
- RIP versions of the success and refusal boxes (POPRIPOK, POPRIPNO).
- 6 new options on the settings screen and in CNF: hold messages, mask
  the code, success box on/off, wait for a key or not, success box and
  refusal box colours. 9 new editable texts in CNF (box titles and lines).

Changed
- MSG layout version 8. The installer merges your CNF edits as before.
- Version shown in the audit trail: "DIAL2FA v0.8".

