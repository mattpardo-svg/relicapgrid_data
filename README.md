TASK: Read-only check of the current branch. Do not change, create or
delete any file. Do not switch branches. Do not commit, merge, pull or push.

Repository folder: C:\dev\Rao_python\testrao

STRICT DATA RULE
Never open, list or read the folders input/, output/ or logs/, or any file
inside them. If a git command shows paths inside these folders, report only
the number of such paths per folder, never the file names.

CHECKS (report the result of each)
1. Current branch name (git branch --show-current).
2. Uncommitted changes: git status --porcelain. Report every modified,
   deleted or untracked path (except input/, output/, logs/: count only).
3. Run git fetch origin (this only downloads remote information).
4. Commits on this branch that are not in main, and the reverse:
   git rev-list --left-right --count main...HEAD
   Report both numbers.
5. Same comparison against the remote main:
   git rev-list --left-right --count origin/main...HEAD
   Report both numbers.
6. Is this branch fully merged into origin/main?
   git branch -r --contains HEAD
   Report whether origin/main is in the list.
7. Content check (covers squash merges): 
   git diff --stat origin/main HEAD
   Report the summary line and the list of files that differ (paths only,
   except input/, output/, logs/: count only). Empty output means the
   branch content is already in origin/main.
8. Does the branch exist on the remote, and is it pushed?
   git rev-list --left-right --count origin/feature/library-license-inventory...HEAD
   If the remote branch does not exist, say so.
9. Local main compared with origin/main:
   git rev-list --left-right --count main...origin/main
   Report both numbers.
10. The last 5 commits of this branch: git log -5 --oneline.
11. The last 5 commits of origin/main: git log -5 --oneline origin/main.

REPORT
A numbered list 1-11, one short line each. Then one line:
"Branch content already in origin/main: yes / no".
No proposals, no fixes.
