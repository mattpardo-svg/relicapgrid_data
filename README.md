TASK: Commit the finished work on the current branch, then write a change
record file. Do not push. Do not change any code, test or document.

Repository folder: C:\dev\rao_prototype_gitlab
Python: .venv\Scripts\python.exe
Never open, list or read input/, output/ or logs/.

PART 1 - COMMIT
1. git branch --show-current must be feature/review-fixes. If not, stop.
2. git add -A -- . ":!.vscode"
3. git status --short: .vscode/ must be the only untracked entry and no
   file may remain unstaged. Show the list.
4. git commit -m "Review fixes: gate exit codes, finite costs, strict CSV rows, empty N-X refresh, resource and error handling"
5. Show git log -1 --stat (summary line only) and the commit hash.

PART 2 - CHANGE RECORD SCRIPT
Write a script OUTSIDE the repository at C:\dev\change_record.py, run it
with: .venv\Scripts\python.exe C:\dev\change_record.py pre-restructuring HEAD
It compares two git refs (here: the tag pre-restructuring and HEAD) using
git show <ref>:<path> to read file contents, and writes
C:\dev\gate_runs\step0_change_record.txt. Use exactly these rules:

TEXT NORMALISATION: decode as UTF-8; replace "\r\n" by "\n".
WHOLE-FILE FINGERPRINT: sha1 of the normalised text with all trailing
  "\n" removed; first 10 hex characters.
BLOCK FINGERPRINT: sha1 of "\n".join(block lines) (lines of the
  normalised text, without line endings); first 8 hex characters.

BLOCKS for .py files (use the ast module on the normalised text):
  - Take the top-level statements of the module in order. The start line
    of a statement is the line of its first decorator if it has one,
    otherwise its lineno.
  - Each def / async def / class statement is its own block, label =
    its name.
  - Consecutive other statements (imports, assignments, expressions,
    if/try at top level, etc.) are merged into one block, label =
    "stmts@" + its start line.
  - A block runs from its start line to the line before the next block's
    start line; the last block runs to the last line of the file.
  - Lines before the first statement form a block labelled "header"
    (only if there are any).
  - If two blocks in one file get the same label, add "#2", "#3" ... to
    the later ones.
BLOCKS for all other files (.md, .txt, .yaml, .ini, ...):
  - A new block starts at every line that begins with "#" (in .md files)
    or at line 1. Label = the line text stripped, cut to 40 characters;
    the first block is "header" if line 1 is not a heading.
  - For non-.md files the whole file is one block labelled "file".

COMPARISON: list the files that differ between the two refs
(git diff --name-status pre-restructuring HEAD). For each file write:
  FILE <status A/M/D/R> <path>   (for R also the old path)
  OLD lines=<n> fp=<10 hex>      (omit for added files)
  NEW lines=<n> fp=<10 hex>      (omit for deleted files)
  then one line per block of the NEW version whose label does not exist
  in the old version (NEW) or whose block fingerprint differs from the
  old block with the same label (CHG):
    <NEW|CHG> <label> <start>-<end> <8 hex>
  then one line per old label that no longer exists:
    DEL <label>
  then: SAME <count of unchanged blocks>
At the end add a section EXTRA with the whole-file fingerprint and line
count at HEAD of src/rao/config/rao_config.yaml and .gitignore
(even if unchanged).
Paths use forward slashes. No file contents in the record, only the
lines described above.

PART 3 - REPORT
Show in chat: the commit hash, the number of FILE entries, and the full
content of C:\dev\gate_runs\step0_change_record.txt.
