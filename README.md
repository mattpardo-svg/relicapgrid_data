TASK: Commit the finished work. Do not push. Do not change any code, test
or document. Never open, list or read input/, output/ or logs/.

1. git branch --show-current must be feature/architecture-test. If not, stop.
2. git add -A -- . ":!.vscode"
3. git status --short: only .vscode/ may remain. Show it.
4. git commit -m "Add architecture tests for module boundaries"
5. Show the commit hash and git log -1 --stat (summary line).
