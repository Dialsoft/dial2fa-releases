
Fixed
- v0.6 stopped the BBS at startup when installed over v0.5 ("ERROR IN
  YES/NO OPTION 32 IN DIAL2FA.MCV"). The installer kept the old
  DIAL2FA.MSG, whose options are numbered differently from the ones the
  new DLL reads. The installer now installs the matching DIAL2FA.MSG
  and merges your edits into it (see New), saves the old one in
  DIAL2FA\BACKUP, and deletes DIAL2FA.MCV so the BBS rebuilds it.
- If the DLL and DIAL2FA.MSG ever do not match, DIAL2FA no longer stops
  the BBS: it stays off and writes "2FA OLD DIAL2FA.MSG" to the audit
  trail. The MSG now carries a layout version (MSGVER) for this check.

New
- MSG merge on upgrade (DIAL2FA\DIALMRG.EXE, same rules as
  Galacticomm's merge1 used by INSTALL and WGSMUP): the new release's
  layout and options, with the text of every option you edited in CNF
  kept. Options you never edited get the new default, so text fixes
  reach your board. The installer runs it for you; zip users can run it
  by hand (see the install guide).

Changed
- Zip install: delete C:\BBSV10\DIAL2FA.MCV before unzipping an upgrade.
- Version shown in the audit trail: "DIAL2FA v0.7".

