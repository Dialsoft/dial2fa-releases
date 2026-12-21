
New
- Sysop key L now lists only the users who have two-factor login turned
  on, in User-ID order: the date they set it up, their last logon with a
  code, backup codes left, failed codes in a row and whether they are
  locked out. Locked users show in red.
- The footer counts the users with 2FA on and the other records (2FA
  off, exempt or reset) that are left out of the list.

Upgrade
- DIAL2FA.MSG changed (MSGVER 17). Setup.exe merges it for you, keeping
  your settings.

Testing
- New logic tests run the list against a stand-in data file: only users
  with 2FA on appear, dates and counts are right, locked users are red,
  a User-ID with no end byte is cut safely, and every line fits 77
  columns.

