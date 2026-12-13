Repository: C:\dev\rao_prototype_gitlab, branch feature/review-fixes.
Rules as before: never open input/, output/, logs/; no commit, no push;
tests test_rao_*, fixtures only, compact; no new tools or packages;
no subagents, no browser code; stop and report on contradictions.

FIRST: stage the current state so the next diff shows only these fixes:
  git add -A -- . ":!.vscode"
Do not commit.

FIXES
1. docs/CHANGELOG.md: rewrite the 2026-12-13 entry as a short plain list
   of what changed in the code. No test counts, no words about runs that
   were deferred, deselected tests, requests or work process.
2. docs/DECISIONS.md: give the new section a neutral heading (no
   "Agreed"); if other entries do not use group headings, remove it.
   Update entry 221 to the rule in fix 5.
3. Warnings on normal paths. Run one mock case with N-X on, outside the
   repository, using the golden case runner, e.g.
     .venv\Scripts\python.exe tests\tools\golden\run_case.py
       mock__ac_iterative__pst+rd+countertrade__nx1 C:\dev\gate_runs\logcheck
   (use the runner's real arguments). In its run log, count every warning
   text that was added on this branch. For each one that appears in this
   normal run: change it to log.debug, or log it once per run with a
   count (reuse an existing once-only helper if one fits). Check at least:
   describe_branch, _fully_disconnected, n0 _matrix_entry, the N-X
   reference matrix, read_header, build_lf_initial, the static PATL
   duration, milp_flows._value, the run_profile RSS sampler, the
   sensitivity table lookup, branch_types. Report a table: message,
   count before, level/handling after. Adjust the new tests that assert
   these warnings accordingly.
   The existing test
   tests\test_rao_run_profile.py::test_without_psutil_the_time_is_logged_with_one_warning
   fails now (4 warnings instead of 1) because of the new RSS sampler
   warning. Fix the code so this test passes UNCHANGED; do not edit it.
4. The empty-refresh warning written by apply_solution_and_refresh must
   not say "AC LOOP" when called from the single pass. Use the smallest
   change.
5. Empty-refresh rule, narrowed: a refresh is rejected when it returns no
   N-X result while the previous N-X result (state.current_lf_nx) was not
   empty. Remove the field NxLoopHooks.requested_contingency_ids, its use
   in apply_solution_and_refresh, the new import of
   _get_must_study_contingencies in run_pipeline.py, and the tests that
   only exist for this field (the initially-empty single-pass case and
   test_rao_pipeline_nx_request_metadata_uses_security_analysis_eligibility).
   Keep all other empty-refresh tests passing.
6. Rename the test class TestCriterion4WithoutAnNxRefresh to a name that
   describes the empty-refresh revert.

THEN
- Re-run the targeted test files of every touched module, including
  tests\test_rao_run_profile.py.
- Write the delta (only these fixes) to C:\dev\gate_runs\step0_fix_diff.txt:
    git diff > C:\dev\gate_runs\step0_fix_diff.txt
- Write git diff --stat (delta) to C:\dev\gate_runs\step0_fix_stat.txt
  and show it in chat, plus the warning table of fix 3.
