The plan is approved with the changes below. Implement PART A ONLY:
network and calculation helpers. Part B (pre_milp/ncp_graph.py) follows
later on its own branch; do not start it. All rules from the task still
apply. Stop before committing.

BRANCH
Work on feature/shared-helpers (already created). First check that
git branch --show-current shows it, git log -1 --format=%h is 9a35f36,
and git status --short shows only .vscode/. If not, stop.

PART A CONTENT
1. src/rao/network_model/ with an empty __init__.py and
   monitored_branches.py: get_monitored_branch_sides,
   get_monitored_branch_limits_and_ae_types, get_scanned_patl_ampere,
   get_monitored_branch_details, tatl_is_above_patl,
   TATL_ABOVE_PATL_TOLERANCE_AMPERE.
2. PROD_ZERO_TOLERANCE_MW moves to data_model.
3. milp/bid_participation.py: ct_ra_mrids, participation_of_bid.
4. milp/solver_settings.py: SOLVER_TIME_LIMIT_SECONDS, SOLVER_MIP_REL_GAP.
   All readers and writers use solver_settings.<NAME> at the moment of
   use. Never import these two values by name.
5. The renames in place from your table (post_ra_congestion_check,
   ac_convergence_loop, single_pass, milp_builder.lead_time_is_usable,
   n0_results_export, nx_security_analysis).
6. post_milp/ct_results_export.py imports CtZone from data_model.
7. The nx_constraint_filter/milp_builder and infeasibility_diagnosis/
   milp_solver cycles are removed, without deferred imports.

CHANGES AND ADDITIONS TO THE PLAN
A. Import style. A module may import a moved function or a fixed constant
   by name when it uses it itself; this is not a compatibility alias. No
   other module or test may reach a moved name through the old module.
   Where a test patches a name, the patch must hit the binding that the
   executed code really uses.
B. Before editing, search ALL tracked Python files with git grep for the
   old names and for milp_solver.SOLVER_, not only src/ and tests/ (for
   example mock_data/, scripts, conftest.py, tests/tools/). Exclude
   input/, output/ and logs/. Report hits outside the planned files.
C. Frozen import: before renaming _get_must_study_contingencies in
   test_rao_frozen_imports.py, read why the name is listed there. If a
   consumer outside this repository depends on it, stop and report.
D. Documentation: if a current document (not DECISIONS.md or
   CHANGELOG.md history) mentions a moved or renamed name or lists the
   modules, update that mention only, and list it.
E. Tests: do not add a test that only checks where a constant is defined.
   For the production tolerance, add a test only if the threshold
   behaviour is not covered yet; otherwise name the existing test.

ORDER OF WORK
1. Write the new tests first and run them: they must fail for the
   expected reason. Report the numbers.
2. Move and rename. Function bodies stay unchanged except for renamed
   calls.
3. Update test_rao_architecture.py. Expected after part A:
   - STAGE_EXCEPTIONS: empty
   - READER_EXCEPTIONS: 10
   - PRIVATE_EXCEPTIONS: 20 (only ncp_parser helpers)
   - CYCLE_EXCEPTIONS: 6 (only ae_switches/ncp_parser)
   - LIBRARY_IMPORTERS and GUI_DEPENDENCIES: unchanged
   Add the network_model rule with synthetic accept and reject cases.
   If a number differs, stop and report.
4. docs/DECISIONS.md: new decision 229 (ownership of the shared helpers
   and solver settings, and why). docs/CHANGELOG.md: one short entry at
   the top with a "Tests:" line and no run status, and correct the date
   of "Network maps input port" from 2026-12-18 to 2026-12-22.

CHECKS BEFORE YOU STOP
- Run the focused tests: all changed test files plus
  test_rao_architecture.py. Wait for the result before ending your turn.
  If a run is too long, split it by file.
- pytest --collect-only -q: report the total number of tests.
- git grep for every old name of part A: no hit left in code or tests.
- For each moved function, compare the old body (git show HEAD:...) with
  the new body and report every difference.
- git diff --check, and git status --short.

REPORT IN CHAT, THEN STOP
1. Files changed, added and deleted, with git diff --stat. List new
   untracked files separately, because git diff does not show them.
2. Fail-first numbers and final focused test numbers.
3. Collected test total.
4. Body comparison result per moved function.
5. Every assertion line that changed in existing tests, with the reason.
6. Results of B, C and D.
7. Final sizes of the exception lists.
8. Any deviation from the plan.
Do not commit, and do not run the full suite or the golden gate.
