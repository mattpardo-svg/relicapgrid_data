Do not start or rerun any test run except the collect-only command below.
The full suite and the gate run separately in a terminal.
Do not change any file.

Write in chat:
1. git status --short. Confirm no tasks.json exists anywhere in the
   repository outside .vscode/, and none is staged or tracked.
2. git diff --stat, plus the line counts of each new untracked file.
3. The number of test cases per file from:
   python -m pytest --collect-only -q tests/test_rao_input_port.py tests/test_rao_cgmes_ncp_adapter.py tests/test_rao_input_port_late_reads.py
4. The full text of src/rao/input_port.py.
5. Any deviation from the approved plan, with the reason.
Then stop.
