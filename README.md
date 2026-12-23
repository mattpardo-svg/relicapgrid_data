The gate passed. Finish part B on feature/ncp-graph:

1. In docs/CHANGELOG.md, entry "2026-12-23 - Shared NCP graph helpers",
   replace the whole line that starts with "- Tests: two fail-first" with:
   - Tests: one graph cache shared by two readers; the outer cache is restored after a nested failure.
   Change nothing else.
2. Run and show the output. Expected: 8ea9d1e55c. If it differs, stop.
   .venv\Scripts\python.exe -c "import hashlib,pathlib;t=pathlib.Path('docs/CHANGELOG.md').read_bytes().decode('utf-8').replace('\r\n','\n').rstrip('\n');print(hashlib.sha1(t.encode('utf-8')).hexdigest()[:10])"
3. Stage all part B changes and the new file (not .vscode/) and commit
   with the message: "Move shared NCP graph helpers to their own module"
4. Show git log --oneline -3 and git status --short.
5. Delete C:\dev\gate_runs\step6a, C:\dev\gate_runs\step6a2 and
   C:\dev\step6a_patch.txt. Do not push.
