TASK: Create a temporary patch script outside the repository, run it,
then delete the script. Do not change anything in the repository. Never
open, list or read input/, output/ or logs/. No subagents.

1. git branch --show-current must be feature/architecture-test and
   git log -1 --format=%h must be 9a35f36. If not, stop.
2. Create C:\dev\make_patch.py with exactly this behaviour.
   Usage: python C:\dev\make_patch.py REPO BASE HEAD OUTFILE
   It reads file contents only through git (git show BASE:path and
   git show HEAD:path) for the files in
   git diff --name-status --no-renames BASE HEAD.
   - fp(text) = first 10 hex chars of sha1 of the UTF-8 text after
     replacing CRLF with LF and removing trailing newlines. Lines = that
     normalised text split on "\n". If any changed file is binary or not
     UTF-8, stop and report.
   - Output, per file in path order:
     FILE {"path": "...", "status": "M|A|D", "OLD": "<fp or ->",
           "NEW": "<fp or ->", "LINES": <new line count or 0>}
     (one line of JSON), then its operations, then a blank line.
     D: no operations. A: only T blocks covering the whole file.
     M: difflib.SequenceMatcher(None, old, new, autojunk=False)
     .get_opcodes(), in order: equal -> "K a..b" (1-based inclusive old
     line numbers); delete -> nothing; insert/replace -> the new lines as
     T blocks, except: if the new lines equal old lines i1..i2 with
     exactly n spaces added to (or removed from) the start of every
     non-empty line, write "I +n a..b" (or "I -n a..b") instead.
   - T block: a line "T <h>" followed by at most 40 literal lines, where
     h = first 8 hex chars of sha1 of the block's original lines joined
     with "\n". Longer runs are split into several T blocks.
   - Literal line: "<s>|<rest>" where s = number of leading spaces and
     rest = the remaining text, with each tab written as <TAB> and
     trailing spaces written as <TS:n> at the end. If any source line
     already contains "<TAB>" or "<TS:", stop and report.
   - After the last file: "END", then
     "TOTAL files=<n> literal_lines=<n> blocks=<n>".
   - Self-test: rebuild every M and A file from the patch alone (plus
     the BASE text for M), check fp(result) equals NEW and every T block
     hash matches. Print "PASS <path>" or "FAIL <path> <reason>".
3. Run:
   .venv\Scripts\python.exe C:\dev\make_patch.py C:\dev\rao_prototype_gitlab feature/input-port-late HEAD C:\dev\gate_runs\step45_patch.txt
4. Delete C:\dev\make_patch.py. Keep step45_patch.txt.
5. Show in chat: the PASS/FAIL list, the TOTAL line, every FILE line, the
   total number of lines in step45_patch.txt, and confirm the script is
   deleted.
