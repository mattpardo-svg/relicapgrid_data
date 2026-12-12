TASK: Read-only comparison of two folders. Do not change, create or delete
any file in either folder. Do not switch branches, commit, pull, merge or
push. The only file you may create is the report file named below.

FOLDER A: C:\dev\Rao_python\testrao
FOLDER B: C:\dev\rao_prototype_gitlab

STRICT DATA RULE
Never open, list or read input/, output/ or logs/ in either folder, or any
file inside them. Skip them completely in the comparison.

PART 1 - STATE OF FOLDER B (git commands run inside folder B)
1. Current branch (git branch --show-current).
2. git status --porcelain: report every path (skip input/, output/, logs/).
3. git fetch origin, then git rev-list --left-right --count HEAD...origin/main
   Report both numbers.
4. git log -1 --oneline (hash and subject).

PART 2 - FILE COMPARISON A vs B
Write a small Python script, saved OUTSIDE both folders at
C:\dev\compare_folders.py, and run it with any available Python. It must:
- Walk both folders recursively.
- Skip these folders everywhere: .git, .venv, venv, input, output, logs,
  __pycache__, .pytest_cache, .mypy_cache, tmp, .tmp, node_modules.
- Compare files by relative path. For each file present in both, compare
  the content after converting CRLF to LF (so line-ending differences do
  not count). Do not print file content.
- Write the report to C:\dev\compare_report.txt with three sections:
  a) ONLY IN A: relative path and size in bytes
  b) ONLY IN B: relative path and size in bytes
  c) DIFFERENT CONTENT: relative path, line count in A, line count in B
  and a count line at the top of each section.

PART 3 - REPORT IN CHAT
- Items 1-4 from Part 1, one line each.
- The three counts from Part 2.
- The full lists a), b), c) if each has at most 40 entries; otherwise the
  first 40 entries and the count of the rest, grouped by top-level folder.
No proposals, no fixes.
