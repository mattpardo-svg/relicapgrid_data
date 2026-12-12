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
