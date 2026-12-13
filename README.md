TASK: Write a compact patch file that describes how each changed file
went from tag pre-restructuring to HEAD. The script and its output live
OUTSIDE the repository. Do not change, add or commit anything in the
repository.

Repository folder: C:\dev\rao_prototype_gitlab
Python: C:\dev\rao_prototype_gitlab\.venv\Scripts\python.exe
Never open, list or read input/, output/ or logs/.

STEP 1 - Write the script C:\dev\make_patch.py
Usage: python C:\dev\make_patch.py <repo> <old_ref> <new_ref> <out_file>
Run it with: C:\dev\rao_prototype_gitlab pre-restructuring HEAD
C:\dev\gate_runs\step0_patch.txt

Rules:
1. Files: the output of git diff --name-status <old_ref> <new_ref>, in
   that order. Read contents with git show <ref>:<path>.
2. Normalise every text: decode UTF-8, replace "\r\n" by "\n", remove all
   trailing "\n", then split on "\n" into lines.
3. Whole-file fingerprint: sha1 of "\n".join(lines), first 10 hex.
4. If any old or new line contains a tab character, or any new line ends
   with a space, stop and report the file and line number.
5. For a modified file: run difflib.SequenceMatcher(None, A, B,
   autojunk=False), where A and B are the old and new lines each with
   .strip() applied. For every "equal" opcode, walk the matched line
   pairs in order and group them into runs with the same indent delta,
   where delta = (leading spaces of the new line) - (leading spaces of
   the old line). A pair where both lines are "" belongs to the current
   run whatever its delta. Each run becomes an op:
     K <a> <b>          old lines a..b unchanged (delta 0)
     I <a> <b> <+n|-n>  old lines a..b with n spaces added/removed at
                        the start of every non-empty line
   Line numbers are 1-based and refer to the OLD file.
   New lines not covered by an equal opcode are written as literal
   blocks (see 6). Old lines not used are simply not referenced.
   Ops are written in the order of the NEW file.
6. Literal block:
     T <count> <8 hex>
   followed by <count> lines, each written as
     <number of leading spaces>|<line with the leading spaces removed>
   An empty line is written as "0|". The 8 hex are sha1 of the
   "\n".join of the original new lines of this block, first 8 hex.
   Split literal blocks into pieces of at most 40 lines; each piece gets
   its own T header.
7. For an added file: the whole file as T blocks (pieces of at most 40
   lines). For a deleted file: only the FILE line with NEW -.
8. Per file write:
     FILE <status> <path> OLD <fp10 or -> NEW <fp10 or -> LINES <new line count>
     <ops>
     END
9. SELF-TEST (required): after writing the file, read it back, rebuild
   every NEW file from the OLD text plus the ops, and compare the
   whole-file fingerprint with NEW. Print one line per file:
   PASS <path> or FAIL <path>. If any FAIL, stop and report.
10. At the end of the output file add one line:
     TOTAL files=<n> literal_lines=<sum of all T counts> ops=<number of K, I and T lines>

STEP 2 - Run it, then report in chat:
- the PASS/FAIL list (it must be all PASS),
- the TOTAL line,
- per file: path and its literal line count, sorted from largest to
  smallest.
Do not paste the patch file content in chat.
