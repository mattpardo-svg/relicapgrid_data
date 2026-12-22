Plan approved, with two checks. Then implement phase 2.

Check 1 - before changing CtGenerator: search src/ for every place where
original_class (or the class name of a countertrade generator) appears
in a log message, warning text, exception message or output file. If any
exists, stop and report: replacing it with excluded_from_countertrade
would change that text.

Check 2 - the seven read_unit_network_data calls in
tests/test_rao_hvdc_sensitivity.py change only by passing the new
callback; every assertion stays identical. The same rule applies to the
other eight test files in your table: call sites, imports and
constructor arguments only.

Order of work:
1. Write the new and extended tests first. Run them and show that they
   fail for the expected reason.
2. Implement as planned.
3. Run the new tests and every existing test file listed in your plan,
   plus test_rao_ct_modes, test_rao_glsk_resolver,
   test_rao_run_pipeline_end_to_end, test_rao_frozen_imports,
   test_rao_exception_logging and test_rao_resource_lifecycle. Do not run
   the full suite or the golden gate.
4. docs/DECISIONS.md: decision 227 under "Input model" (new entry only).
   docs/CHANGELOG.md: one short entry at the top, same style as the
   previous entries, with one "Tests:" line giving the number of new
   tests. No run status.
5. git diff --check must print nothing.

Do not commit. When done, write in chat: the result of check 1;
fail-first evidence; focused test results per file; git diff --stat plus
line counts of new files; the new and changed InputSource methods as
implemented; any deviation from the plan, with the reason. Then stop.
