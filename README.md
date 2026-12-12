TASK: Prepare the repository for new work: update main, create the Python
environment, verify that everything is clean and passing, then tag main.
Do not change any code, test or document. Do not commit. Do not push.
If any step fails or gives an unexpected result, STOP and report. Do not
try to fix anything.

Repository folder: C:\dev\rao_prototype_gitlab

STRICT DATA RULE
Never open, list or read the folders input/, output/ or logs/, or any file
inside them. If a command shows paths inside these folders, report only
the number of such paths per folder, never the file names.

PART 1 - SWITCH TO MAIN AND UPDATE
1. git status --porcelain. Expected: empty. If not, stop and report.
2. git switch main
3. git fetch origin
4. git pull --ff-only origin main
   If this is not a fast-forward, stop and report.
5. git rev-list --left-right --count main...origin/main. Expected: 0 0.
6. git log -1 --oneline. Report hash and subject.

PART 2 - CREATE THE PYTHON ENVIRONMENT
7. Confirm that no .venv folder exists in the repository folder. If one
   exists, stop and report.
8. Find the Python version the project requires: check README.md,
   .devcontainer files and any python version file. Report what you found.
9. List the installed Python versions (py -0p). Pick the installed version
   that matches step 8. If none matches, or step 8 found nothing, stop and
   report the list.
10. Create the environment with that Python:
    py -<version> -m venv .venv
11. Install the packages:
    .venv\Scripts\python.exe -m pip install --upgrade pip
    .venv\Scripts\python.exe -m pip install -r requirements.txt
    Report the last lines of the install output and any error or warning.
12. .venv\Scripts\python.exe -m pip check. Report the result.
13. Report the installed versions of: pypowsybl, pyomo, highspy, numpy,
    pandas, streamlit, pillow, rdflib. Compare each with requirements.txt
    and report any difference.
14. Confirm that .venv is ignored by git: git check-ignore -v .venv
    and that git status --porcelain is still empty.

PART 3 - CLEAN CHECK
15. Local branches: git branch -vv. For each branch other than main,
    report whether it is fully merged into main (git branch --merged main).
16. git stash list. Expected: empty.
17. Tracked data check: run git ls-files and report any tracked file
    ending in .zip, .xml, .uct or .csv that is NOT under tests/fixtures/
    or tests/tools/golden/. Paths only, do not open the files.
    Expected: none.
18. git check-ignore -v input/x output/x logs/x
    Report the matching .gitignore line for each.

PART 4 - TESTS AND GATE
Always use .venv\Scripts\python.exe, never pytest.exe or a global python.
19. .venv\Scripts\python.exe -m pytest -q
    Report the final summary line. Expected: 2745 passed, 4 skipped.
20. Run the gate into a folder OUTSIDE the repository:
    .venv\Scripts\python.exe tests/tools/golden/run_gate.py C:\dev\gate_runs\baseline baseline none
    Report the exit code AND every stage of the gate's printed summary
    with its pass/fail result. Do not rely on the exit code alone.
21. git status --porcelain. Expected: still empty (the tests and the gate
    must not leave files in the repository). Report any path.

PART 5 - TAG (only if every check above passed)
22. If steps 1-21 all match the expected results, create an annotated tag:
    git tag -a pre-restructuring -m "State before restructuring"
    Do not push the tag.
23. If any check failed, do NOT create the tag. Stop and report.

REPORT FORMAT
A numbered list 1-23, one short line per item with the result. For any
item that did not match the expected result, add one line explaining what
was found. No proposals, no fixes.
