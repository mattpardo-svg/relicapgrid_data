TASK: Write a standalone patch script outside the repository, run it, and
report. Do not change anything in the repository. Never open, list or read
input/, output/ or logs/. No subagents.

1. Create C:\dev\make_patch.py (outside the repository). Usage:
   python C:\dev\make_patch.py REPO BASE HEAD OUTFILE
   It reads file contents only through git (git show BASE:path and
   git show HEAD:path) for the files in
   git diff --name-status --no-renames BASE HEAD.

2. Definitions
   - fp(text) = first 10 hex chars of sha1 of the UTF-8 text after
     replacing CRLF with LF and removing trailing newlines.
   - Lines = that normalised text split on "\n".
   - If any changed file is binary or not UTF-8, stop and report.

3. Output format (plain text, one item per line)
   For each file, in path order:
   FILE {"path": "...", "status": "M|A|D", "OLD": "<fp or ->",
         "NEW": "<fp or ->", "LINES": <new line count or 0>}
   (one line of JSON). Then its operations, then a blank line.
   - D (deleted): no operations.
   - A (added): only T blocks covering the whole file.
   - M (modified): use difflib.SequenceMatcher(None, old, new,
     autojunk=False).get_opcodes(), in order:
       equal   -> "K a..b"  (1-based inclusive old line numbers)
       delete  -> nothing
       insert / replace -> the new lines as T blocks, except: if the
         new lines equal old lines i1..i2 with exactly n spaces added
         to (or removed from) the start of every non-empty line,
         write "I +n a..b" (or "I -n a..b") instead.
   - T block: a line "T <h>" followed by at most 40 literal lines,
     where h = first 8 hex chars of sha1 of the block's original lines
     joined with "\n". Longer runs are split into several T blocks.
   - Literal line: "<s>|<rest>" where s = number of leading spaces and
     rest = the remaining text, with each tab written as <TAB> and
     trailing spaces written as <TS:n> at the end. If any source line
     already contains "<TAB>" or "<TS:", stop and report.
   After the last file: a line "END", then a line
   "TOTAL files=<n> literal_lines=<n> blocks=<n>".

4. Self-test (required): rebuild every M and A file from the patch
   alone (plus the BASE text for M) and check that fp(result) equals
   NEW and every T block hash matches. Print one line per file:
   "PASS <path>" or "FAIL <path> <reason>".

5. Run it:
   .venv\Scripts\python.exe C:\dev\make_patch.py C:\dev\rao_prototype_gitlab feature/rao-inputs HEAD C:\dev\gate_runs\step3_patch.txt
   HEAD must be feature/input-port-late at 46aa15d; check first and
   stop if not.

6. Show in chat: the PASS/FAIL list, the TOTAL line, and every FILE line,
   plus the number of literal lines per file.
