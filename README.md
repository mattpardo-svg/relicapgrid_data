TASK: Commit the finished work, then write a patch file outside the
repository. Do not push. Do not change any code, test or document.
Never open, list or read input/, output/ or logs/.

1. git branch --show-current must be feature/rao-inputs. If not, stop.
2. git add -A -- . ":!.vscode"
3. git status --short: only .vscode/ may remain. Show it.
4. git commit -m "Add RaoInputs input container"
5. Show the commit hash and git log -1 --stat (summary line).
6. Run the existing patch script (same rules as before):
   .venv\Scripts\python.exe C:\dev\make_patch.py C:\dev\rao_prototype_gitlab feature/review-fixes HEAD C:\dev\gate_runs\step2_patch.txt
7. Show in chat: the PASS/FAIL list, the TOTAL line, and every FILE line
   of step2_patch.txt (path, OLD, NEW, LINES).
