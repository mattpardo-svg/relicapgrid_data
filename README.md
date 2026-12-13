Change rule 4 and rule 5 of the patch script as follows, then run it again.
Everything else stays as specified.

Rule 4 (replaces the old rule 4):
- Tabs and trailing spaces in OLD lines are allowed.
- An I op may only use old lines whose leading whitespace consists of
  spaces only. If a matched pair has a tab in the leading whitespace of
  either line, write that new line as a literal line instead.
- In literal lines, write every tab character as <TAB> and write trailing
  spaces as <TS:n> at the end of the line (n = number of trailing spaces,
  removed from the text). The leading-space count before "|" stays as
  before. The 8-hex block fingerprint is still computed on the original
  lines (real tabs and spaces).
- If the text "<TAB>" or "<TS:" already occurs in any new line, stop and
  report the file and line.
- The self-test must decode <TAB> and <TS:n> back when rebuilding.

Then report as specified: the PASS/FAIL list, the TOTAL line, and the
literal line count per file, largest first.