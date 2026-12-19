
Changed
- Module name is now "DIAL2FA Two-Factor Login" (was "Two-Factor Login
  (DIAL)"). The Menu Tree module pick list is sorted by this name, so the
  module now sits with your other DIAL modules instead of under T.
- Version shown in the audit trail: "DIAL2FA v0.4".

Checked
- The build was compared against the SDK's Visual C++ settings (8 byte
  struct alignment, unsigned chars, C calling convention). The module
  block and the BBS structures DIAL2FA uses lay out the same way.

