
New
- The logon code prompt is a popup box drawn over the screen for ANSI
  callers, with a title bar, the code field in its own colours, a message
  line for wrong or reused codes, and an optional shadow.
- 13 new sysop options (settings screen and CNF): popup on/off, frame
  style (SINGLE, DOUBLE, BLOCK), shadow, clear screen afterwards, row,
  column, width, frame / text / background colours, code field colours,
  and the title.
- RIPscrip popup for RIP callers. The MSG file now has an English/RIP
  language column; the RIP popup is the English/RIP version of the POPRIP
  text block, so sysops can redesign it in RIPaint. Callers in other
  languages, or when no RIP language is defined, get the ANSI popup.
- Non-ANSI callers still get the plain one-line prompt.

Changed
- Setup screen: the typed-out key now says "Both lines are ONE key", and
  both lines are the same bright white.
- Install guide: if the offline Menu Tree editor does not list the
  module, add the page with Menu Magician while the BBS is running.
- Version shown in the audit trail: "DIAL2FA v0.6".

