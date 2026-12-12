TASK: Check that the repository is in a clean, fully committed state before
new work starts. If everything is clean, mark the current main with a tag.
Do not change any code, test or document. Do not commit. Do not push.

Repository folder: C:\dev\Rao_python\testrao

STRICT DATA RULE
Never open, list or read the folders input/, output/ or logs/, or any file
inside them. If a git command shows paths inside these folders, report only
the number of such paths per folder, never the file names.

PART 1 - GIT STATE (report the result of each check)
1. Current branch name (git branch --show-current). It must be main.
2. Working tree: run git status --porcelain. Report every modified, deleted
   or untracked path, except paths inside input/, output/ and logs/ (for
   those, give only a count per folder). Expected: nothing.
3. Stashes: git stash list. Expected: empty.
4. Remote: run git fetch origin, then compare main with origin/main:
   git rev-list --left-right --count main...origin/main
   Report both numbers. Expected: 0 0.
5. Report the full commit hash and subject of main (git log -1).
6. Local branches: git branch -vv. For each branch other than main, report
   whether it is fully merged into main (git branch --merged main).
7. Tracked data check: run git ls-files and report any tracked file ending
   in .zip, .xml, .uct or .csv that is NOT under tests/fixtures/ or
   tests/tools/golden/. Report the path only, do not open the file.
   Expected: none.
8. Check that input/, output/ and logs/ are ignored by git:
   git check-ignore -v input/x output/x logs/x
   Report the matching .gitignore line for each.

PART 2 - ENVIRONMENT
9. Python version used by the project's .venv.
10. Installed versions of: pypowsybl, pyomo, highspy, numpy, pandas,
    streamlit, pillow, rdflib (pip show or pip list from the .venv).
    Compare each with requirements.txt and report any difference.

PART 3 - TESTS AND GATE (baseline)
11. Run the full test suite with the project's .venv:
    python -m pytest -q
    Report the final summary line. Expected: 2745 passed, 4 skipped.
12. Run the gate into a folder OUTSIDE the repository:
    python tests/tools/golden/run_gate.py C:\dev\gate_runs\baseline baseline none
    Report the exit code AND read the gate's own printed summary: report
    every stage with its pass/fail result. Do not rely on the exit code
    alone; report any stage that failed even if the exit code is 0.

PART 4 - TAG (only if every check above passed)
13. If checks 1-12 all match the expected results, create an annotated tag
    on main:
    git tag -a pre-restructuring -m "State before restructuring"
    Do not push the tag.
14. If any check failed, do NOT create the tag. Stop and report.

REPORT FORMAT
A numbered list 1-14, one short line per item with the result. For any
item that did not match the expected result, add one line explaining
what was found. No proposals, no fixes.
