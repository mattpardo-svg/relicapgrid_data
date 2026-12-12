Continue the previous task from step 17. Same rules as before (no changes,
no commit, no push, never open input/, output/ or logs/; long commands
write to the log files in C:\dev\gate_runs and you wait until they finish).

17. Do not write a script. Run exactly this in PowerShell inside
    C:\dev\rao_prototype_gitlab:
    git ls-files -- "*.zip" "*.xml" "*.uct" "*.csv" | Where-Object { $_ -notmatch '^(tests/fixtures/|tests/tools/golden/)' }
    Report every path it prints (paths only; for paths under input/,
    output/ or logs/ report only a count). Empty output = passed.
    Also report: git ls-files input/ output/ logs/  (paths are allowed here
    only if they are README.md or .gitkeep; otherwise give only a count).
Then do steps 18 to 23 exactly as in the previous task.

Report steps 17-23 in the same format as before.
