Do not wait for the focused regression batches. The full suite will be run
separately in a terminal and covers them. Finish the report without them.
Do not change any code; if you find a problem, report it and stop.

1. Stop any pytest process you started that is still running, and confirm
   that none remains. Delete your temporary shared-helpers-part-a files
   outside the repository.
2. Run pytest --collect-only -q and report the total. Expected: 3065
   (3045 before, plus 20 new cases). Explain any difference.
3. Run only these short tests and report the summary line:
   tests/test_rao_shared_helpers.py, tests/test_rao_architecture.py,
   tests/test_rao_frozen_imports.py, tests/test_rao_input_port.py
4. Compare each moved function's old body (git show HEAD:...) with the
   new body. Give one line per function: identical, or the exact
   difference.
5. Report:
   - git diff --stat, the untracked files, git diff --check and
     git status --short
   - every assertion line changed in existing tests, with the reason
   - why _get_must_study_contingencies is listed in
     test_rao_frozen_imports.py
   - every place that reads or writes solver_settings.<NAME>, as
     file:line, and confirmation that neither value is imported by name
   - the full diff of README.md and of any other current document
   - the text of decision 229 and of the new CHANGELOG entry
   - any deviation from the plan
Then stop. Do not commit, and do not run the full suite or the golden gate.
