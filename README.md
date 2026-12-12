Decisions:

1. settings.json: report its full path, whether it was tracked by git,
   and whether it existed before this task. If it was tracked or existed
   before, restore it (git checkout or from the recycle bin) and report.

2. Item A - authorized:
   - Change the three stage scripts so they exit with code 1 whenever
     they report a failure or a difference, 0 otherwise.
   - Change the test in tests\test_rao_golden_compare.py that expects a
     successful exit when differences exist: it must now expect exit
     code 1. Report the old and new assertion.
   - Rule R4 is narrowed: the scripts under tests\tools\golden\ may be
     changed for this item. Golden data (baseline zip files, fingerprint
     files, expected outputs) must still never be changed.
   - Before changing, check every caller of these three scripts (other
     scripts, tests, docs). If any caller relies on exit code 0 when
     differences exist, STOP and report.
   - Fail-first test with a synthetic difference and a synthetic failing
     stage, in a temporary folder.

3. Item B - authorized:
   - Change tests\test_rao_fixture_cli.py so it never touches input\,
     output\ or logs\: give the CLI explicit paths inside the pytest
     tmp_path, with source files from tests\fixtures. Do not change the
     CLI's default paths. If the CLI has no way to pass a path, add a
     minimal optional parameter (default = current behaviour) and report.
   - Fix the remaining raw zip comparison to compare member names and
     content.

4. Item E - narrowed:
   - Fix only the 2 object-identity checks and the 1 determinism check.
   - Do NOT change the 51 NaN checks (x != x). List them by file and line
     count in C:\dev\gate_runs\step0_status.txt as "kept, correct NaN
     idiom".

Continue with STEP 3 to STEP 6 for items A-I and K (J kept). All other
rules stay as they are.
