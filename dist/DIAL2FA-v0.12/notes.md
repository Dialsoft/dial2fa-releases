New
- Automatic test suite that runs on every build; nothing is packaged
  unless it all passes:
  - TOTP, HOTP, HMAC-SHA1, SHA-1 and Base32 against the official test
    vectors (RFC 6238, RFC 4226, RFC 2202, FIPS 180-4, RFC 4648).
  - 900 box drawings (code popup, success and refusal boxes, setup offer
    box) at every width, position and frame, proven to stay on screen.
  - Settings screen checked against its field list and buffer size (the
    v0.9 crash would now fail the build).
  - Every earlier DIAL2FA.MSG upgraded with DIALMRG, sysop edits kept.
  - CNF option defaults, RIP blocks, version numbers and credits checked.
- Install guide: new TESTING, SOURCES and CREDITS sections. Source files
  list the specifications they were written from.

Unchanged
- No change to how the module works. MSG layout version stays 10.
- Version shown in the audit trail: "DIAL2FA v0.12".

By Marc (Dialsoft) and Claude (Anthropic AI).
