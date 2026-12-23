TASK: Create a patch file with the existing script. Do not change anything
in the repository. Never open, list or read input/, output/ or logs/.

1. git branch --show-current must be feature/architecture-test and
   git log -1 --format=%h must be 9a35f36. If not, stop.
2. C:\dev\make_patch.py must exist. If not, stop and report.
3. Run:
   .venv\Scripts\python.exe C:\dev\make_patch.py C:\dev\rao_prototype_gitlab feature/input-port-late HEAD C:\dev\gate_runs\step45_patch.txt
4. Show in chat: the PASS/FAIL list, the TOTAL line, every FILE line, and
   the total number of lines in step45_patch.txt.
