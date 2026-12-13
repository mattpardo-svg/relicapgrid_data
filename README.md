TASK: Check a list of known review items, fix the open ones, and test each
fix. Work on a new branch. Do NOT commit in this task. Do NOT run the full
test suite or the gate in this task (they take too long; they are run
separately afterwards).

Repository folder: C:\dev\rao_prototype_gitlab
Python: always use .venv\Scripts\python.exe (never pytest.exe or a global
python).

=====================================================================
RULES (apply to everything below)
=====================================================================
R1. Never open, list or read input/, output/ or logs/, or anything inside
    them. Nothing from them in code, tests, docs or logs.
R2. Tests: file names test_rao_*.py; use only tests/fixtures (the mock
    grid) or small synthetic cases built in the test. Tests test code,
    never document content.
R3. Fail-first: for every behaviour fix, write the test first, run it and
    confirm it FAILS on the current code, then fix, then confirm it
    PASSES. Report both results. If a new test passes before the fix,
    stop and report it (except item 8, see there).
R4. Never change a golden file, a fingerprint file or anything under
    tests/tools/golden/ to make a test pass.
R5. Do not add Ruff or any new tool or package. Do not change
    requirements.txt.
R6. Code comments: short, describing the current code only. Decision
    history goes to docs/DECISIONS.md. A short entry goes to
    docs/CHANGELOG.md.
R7. No personal, company, tool or product names anywhere in the repo.
R8. Change only what each item asks. No refactoring, no renaming, no
    formatting changes elsewhere.
R9. If what you find contradicts this task, or an item is unclear, STOP
    and report. Do not improvise.
R10. Targeted test runs only: run the test files you touch or add, plus
     the existing test files of the module you change, e.g.
     .venv\Scripts\python.exe -m pytest -q tests\test_rao_xxx.py
     If one run takes longer than 10 minutes, stop it and report.

=====================================================================
STEP 1 - BRANCH
=====================================================================
1. git status --porcelain must be empty; current branch must be main.
2. git switch -c feature/review-fixes

=====================================================================
STEP 2 - STATUS CHECK (read only)
=====================================================================
For each item A-K below, report: DONE / PARTLY / OPEN, with evidence
(file, function, line numbers, and the test that covers it if any).
Write this report to C:\dev\gate_runs\step0_status.txt and show it in chat.
Then continue with STEP 3 for every item that is PARTLY or OPEN.

A. Gate exit code: tests/tools/golden/run_gate.py exits non-zero when ANY
   stage fails (matrix, fingerprints, link check), not only one stage.
B. Fixture zip checks compare zip members by name and content, not raw
   zip bytes. README file name is README.md (exact case).
C. Hidden tests: two test functions with the same name in one test module
   or one test class (the second silently replaces the first). Write a
   temporary scan script OUTSIDE the repo (C:\dev\scan_tests.py) using the
   ast module over tests\test_rao_*.py. Report every duplicate.
D. Dead test helper: a helper function in tests that is never called and
   uses a name that is not defined or imported. Report it.
E. Self-comparisons in tests: an assert or comparison whose two sides are
   the same expression (e.g. x == x, x != x). Use the same temporary
   scan script (compare ast.dump of both sides). Report every case and
   what it is meant to check (NaN check, determinism check, other).
F. Finite penalties: every config or input validator for penalty factors,
   penalty references and costs (PST, redispatch, countertrade, HVDC)
   rejects NaN and infinity with a clear error that names the key.
G. CSV rows: the shared CSV writer for the result files rejects a row that
   has a key not in the file's column list, or lacks a column of the list.
H. Empty N-X refresh (see STEP 3, item H).
I. Voltage restore after a load-flow failure inside the AC loop: covered
   by a test that uses the real voltage snapshot and restore functions
   (not stubs)?
J. Default-config fallback: when a key is missing from the active
   rao_config.yaml, the value from the default config file is used.
K. File handling and errors in src/: (K1) files opened without a "with"
   block; (K2) "except" blocks that swallow an exception without logging
   it (pass, continue or return without a log line).

=====================================================================
STEP 3 - FIXES (only items that are PARTLY or OPEN)
=====================================================================
A. Make run_gate.py exit with code 1 if any stage fails, 0 only if all
   pass. Test with a synthetic failing stage (no real gate run).

B. Compare fixture zips by sorted member names and member content.
   Rename the README file to README.md if the case differs, and fix links.

C. Duplicate test names: rename the hidden (first) test to a unique name
   so both run. If the hidden test fails when it runs, STOP and report;
   do not change the code under test.

D. Delete the dead helper. Confirm nothing references it.

E. Rewrite each self-comparison so its intent is explicit and the check
   is the same: NaN checks use math.isnan (or numpy.isnan for arrays);
   a determinism check compares two separately computed results.

F. Reject non-finite values (math.isfinite) in the validators that accept
   them today. Error message names the key. Fail-first test per validator.

G. In the shared CSV writer: raise a clear error (file name and the
   unknown or missing column names) when a row has an unknown key or
   lacks a declared column. If any existing writer relies on missing or
   extra keys (the module's existing tests fail), STOP and report.

H. EMPTY N-X REFRESH - agreed rule:
   An N-X refresh that returns no result for any contingency, while the
   list of contingencies given to it is not empty, is treated like a
   non-converged AC load flow. Partial loss (some contingencies missing)
   stays as it is today.
   H1. calculation_mode ac_iterative (function apply_solution_and_refresh
       in src\rao\milp\ac_convergence_loop.py and the loop that calls it):
       today the previous N-X results are kept and the loop continues.
       New: the loop stops and the network is reverted exactly as for a
       load-flow failure (last converged state; original network at
       iteration 1), using the existing revert path and the existing
       REVERTED_* status values. Do not add a new status value.
       The stop reason is recorded as "nx_refresh_empty" in the existing
       field that records why the loop ended, and one WARNING log line
       says so. If no such field exists, STOP and report.
   H2. calculation_mode ac_single_pass (run_final_check in
       src\rao\milp\single_pass.py): today the initial N-X results are
       kept and the status stays SINGLE_PASS. New: the original network
       is reported, exactly as for a failed apply in single pass (status
       REVERTED_NON_CONVERGENT, no further final-check security
       analysis), with stop reason "nx_refresh_empty" and one WARNING
       log line.
   H3. calculation_mode dc: do not change. Report what it does today in
       this case.
   H4. Tests (fail-first, mock fixture, empty refresh simulated by
       patching the N-X security analysis call to return an empty
       result): ac_iterative at iteration 1 and at iteration 2 (status,
       reason, reverted state, loop stopped, N-X results in the outputs
       belong to the reported state); ac_single_pass (status, reason,
       original network reported); partial loss unchanged.
       The existing test
       test_a_final_check_without_a_n_x_result_says_so_and_keeps_the_previous_n_x_state
       in tests\test_rao_single_pass.py describes the old behaviour:
       change it to the new behaviour and report the change. Do not
       change any other existing test for this item without reporting.

I. Voltage restore: add a test for the AC-loop load-flow failure path
   that uses the real snapshot and restore functions on the mock
   fixture: fail the load flow at iteration 2 and check that all bus
   voltages equal the snapshot after the revert. This test is expected
   to PASS at once (the code exists); report that. No code change.

J. Default-config fallback: when the active config lacks a key, take the
   value from the default config file and write one log line naming the
   key. First report how config loading works today (files, function).
   If today a missing key raises an error on purpose, or the defaults
   come from somewhere else, STOP and report.

K. K1: use "with" for the files found. K2: add a log line (logger
   .warning with the exception) to each swallowing "except" block in
   src\rao and src\rao_pages. Do not change the control flow. List any
   block where you think continuing gives wrong results, but do not
   change it.

=====================================================================
STEP 4 - DOCS
=====================================================================
- docs/DECISIONS.md: one entry "Empty N-X refresh" with the rule of item
  H and the reason (results from an older operating point must not be
  reported as the result of the new one; same handling as a non-converged
  load flow). One short entry per other behaviour change (F, G, J).
- docs/CHANGELOG.md: one short entry listing the fixed items in plain
  words.

=====================================================================
STEP 5 - STOP AND REPORT (do not commit)
=====================================================================
1. git status --porcelain: list every changed and new file.
2. For each item A-K: status before, what changed (files, functions),
   tests added or changed, fail-first result (fail before / pass after).
3. The result line of every targeted test run.
4. Anything you stopped on or could not do.
Write the report also to C:\dev\gate_runs\step0_report.txt.

=====================================================================
STEP 6 - REVIEW FILES (do not commit)
=====================================================================
1. Write the full diff of changed tracked files to
   C:\dev\gate_runs\step0_diff.txt:
   git diff > C:\dev\gate_runs\step0_diff.txt
2. Write a list of new (untracked) files with their line counts to
   C:\dev\gate_runs\step0_new_files.txt.
3. Write git diff --stat to C:\dev\gate_runs\step0_stat.txt and show it
   in chat.

   RESUME: this task was already partly done on branch feature/review-fixes.
Do NOT start over and do NOT redo finished items.
First: git branch --show-current (must be feature/review-fixes),
git status --short, and read C:\dev\gate_runs\step0_status.txt and
C:\dev\gate_runs\step0_report.txt (if present) to see what is done.
Report the state in a short table, then continue.

DECISIONS ALREADY MADE (apply them):
J: keep current behaviour (missing key raises ConfigKeyError, Decision
   19). No change.
H: record "nx_refresh_empty" in the existing in-memory field
   termination_reason and write it only where other termination reasons
   are written today; no new columns or files. Do not change the out-of-
   date document; report it. dc unchanged.
A: the three stage scripts under tests\tools\golden\ may be changed to
   exit with code 1 on failure or difference; update the test that
   expected exit 0 with differences. Golden data (baseline zips,
   fingerprint files, expected outputs) must never be changed.
B: the fixture CLI test must use pytest tmp_path and tests\fixtures, never
   input\, output\ or logs\. Do not change CLI defaults (add a minimal
   optional path parameter only if needed). Compare the remaining raw zip
   by member names and content.
E: fix only the 2 object-identity checks and the 1 determinism check.
   Leave the 51 NaN checks (x != x) unchanged.
Logger: the existing test setup writing a GUI log under logs\ is allowed
   for now. Do not change conftest.py or the logger.
G: generating_unit_rows() omits the declared columns
   ct_participation_factor_down, ct_participation_factor_up and zone_id.
   Fix that function so every row always contains all declared columns,
   with an empty value where it has none today, so the written CSV stays
   identical. Keep the strict row check in the CSV writer. If any other
   writer omits declared columns, fix it the same way and list it.
Tests: compact, use pytest.mark.parametrize.
Docs: change only docs/DECISIONS.md and docs/CHANGELOG.md. Report any
   other document you changed (for example Spec_Coverage.md) and why.

Then finish the open items, re-run the targeted tests of every item, and
do STEP 4 to STEP 6.

ADDITIONAL STATE AND DECISIONS (since the RESUME block was written):
G: three producers were fixed to supply explicit empty values for
   declared columns (generating units, TSO-limit rows, N-0 loading rows).
   For the N-X CSV: select only the declared columns right before writing
   (an export projection); keep the internal fields for the overload
   calculations. No change to the written CSV content.
DECISIONS.md: an earlier edit of this file was interrupted. Check
   git diff docs/DECISIONS.md: existing entries must be unchanged (no
   removed or changed lines). If any existing line was removed or changed,
   rebuild the file from git show HEAD:docs/DECISIONS.md and add only the
   new entries at the end. Report what you found.
Spec_Coverage.md: report the change made to it. If it is not needed for
   items A-K, revert it (git checkout -- docs/Spec_Coverage.md).
.vscode/: editor settings folder, leave it untracked, do not commit it.
Work sequentially. Do not start helper agents or subagents. Do not run
   any browser or Playwright code.
