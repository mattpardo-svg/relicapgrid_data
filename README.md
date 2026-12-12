Decision on the logger: the existing autouse fixture in tests\conftest.py
creates a GUI log handler that WRITES a log file under logs\. This is
existing test behaviour and is allowed for this task: rule R1 forbids
opening, listing or reading those folders and putting their content in
code, tests, docs or logs; it does not forbid this existing write. Do not
change conftest.py or the logger now. Record it in
C:\dev\gate_runs\step0_status.txt as "known: test setup writes a GUI log
under logs\; to be fixed with the logging-at-import-time item".

Keep new tests compact: use pytest.mark.parametrize instead of repeated
test functions, and do not add more cases than needed to show the fix.
If item F already has repeated test functions, merge them into
parametrized tests (same cases, less code).

Continue the task: finish items A, B, C, D, E (narrowed), G, H, I, K,
re-run the targeted tests for F after the scope narrowing, then STEP 4 to
STEP 6. All other rules stay as they are.
