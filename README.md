TASK: Step 6a, phase 1 of 2: plan only. Read the code and write a plan in
chat, then STOP. Do not change any file in this phase.

RULES (apply to this phase and the next)
- Never open, list or read input/, output/ or logs/ (non-public data).
  Nothing from them in code, tests, docs or logs.
- No subagents. Do not run the full test suite or the golden gate; they
  are run separately in a terminal.
- Refactoring only: no behaviour change. The golden gate must show
  0 differences. Never change a golden file to make a test pass.
- Code is moved, not copied: each piece of logic exists exactly once. No
  wrapper or alias is left at the old location. If one seems
  unavoidable, report it with the reason; do not decide it yourself.
- Existing tests may change only in imports, call sites, monkeypatch
  targets and expected logger names of moved functions. Assertions stay
  otherwise identical. List every affected test file in the plan.
  Anything more: stop and report.
- New tests are named tests/test_rao_*.py, use only tests/fixtures or
  small synthetic data, are written fail-first, and test code, never
  document content.
- No personal, company, tool or model names anywhere in the repository,
  branch names or commit messages.
- Comments short, describing the current code only. Decision history goes
  to docs/DECISIONS.md (new entries only; never reword an existing
  decision); a short entry goes to docs/CHANGELOG.md (no run status).
- If findings contradict this task, stop and report instead of improvising.

STARTING POINT
1. git branch --show-current must be feature/architecture-test, and
   git log -1 --format=%h must be 9a35f36. git status --short may show
   only .vscode/. If not, stop.
2. Create branch feature/shared-helpers from there (git switch -c).
   Do not commit in this phase.

BACKGROUND
tests/test_rao_architecture.py (decision 228) lists the known boundary
exceptions: 59 private cross-module imports, 9 entries for 3 deferred
import cycles, 6 stage-direction entries and 11 reader entries. This step
empties the private, cycle and stage lists by moving shared helpers to
the module where they belong and giving them public names.
Target layout, reached over several steps:
  input_adapters/  format-specific reading
  network_model/   neutral network functions, monitored branches, limits
  pre_milp/        calculation before the MILP
  milp/            model, solver, AC loop
  post_milp/       results and output files
Moving the NCP/CGMES reader modules and splitting cgmes_loader.py belong
to a LATER step. Do not move whole modules in this step.

SCOPE
1. New package src/rao/network_model/ for the monitored-branch and limit
   helpers now in milp/milp_builder.py that other modules use:
   _get_monitored_branch_sides, _get_monitored_branch_limits_and_ae_types,
   _get_scanned_patl_ampere, tatl_is_above_patl, and the constant
   PROD_ZERO_TOLERANCE_MW if it fits there (propose the best home). They
   get public names. network_model must not import pre_milp, milp,
   post_milp, input_adapters or run_pipeline.
2. A small shared module in pre_milp/ (propose the name, for example
   ncp_graph.py) for the reading helpers now in pre_milp/ncp_parser.py
   that other reader modules use: _load_graph, _frag, _iso_to_hhmmz,
   _enum_token, _eq_subjects_of_type, _eq_value, _eq_terms,
   _parse_reaction_time_minutes, _generator_of_unit, _OTHER_RESOURCES, and
   the namespace NC. Move also what they need, so that the new module
   does not import ncp_parser. If a helper fits better elsewhere, say so.
   This must remove the cycle ae_switches <-> ncp_parser.
3. Remaining private cross-module imports: give the helper a public name
   where it is, or move it if the current module is clearly the wrong
   home. This covers the helpers shared by ac_convergence_loop,
   single_pass, dc_pass and post_ra_congestion_check, _ct_ra_mrids,
   _participation_of_bid, _lead_time_is_usable, _cumulative_signed_
   rd_volume_mw, _get_must_study_contingencies and
   _register_contingencies. State the choice and reason per helper.
4. The other two cycles: nx_constraint_filter <-> milp_builder, and
   infeasibility_diagnosis <-> milp_solver. Propose how to remove each
   without a deferred import.
5. post_milp/ct_results_export.py imports CtZone from data_model instead
   of pre_milp.ct_units (removes one reader exception).
6. docs/CHANGELOG.md: the entry "2026-12-18 - Network maps input port" has
   a wrong date; it must be 2026-12-22. Change only the date.
NOT IN SCOPE: unused imports, dead variables, NaN checks, docstring
corrections, removal of redundant tests. Report what you notice.

CONSTRAINTS FOR 0 DIFFERENCES (the plan must show how each is kept)
1. Module-level settings. Some module attributes are written at run time
   (for example by run_pipeline.py on milp_builder or milp_solver) or by
   tests. For every helper that moves, list each module global it reads,
   who writes it and when. A moved helper must see the same value at
   the same moment. Never bind such a value at import time.
2. Run-scoped state. The graph cache, run cache, warned-once and
   reset-once state exist exactly once and keep the same scope and
   reset points. Say in which module each lives after the move and who
   uses it.
3. Log records: same text, level and order. If a moved function logs
   under its module's logger, list the messages and propose whether the
   logger name stays or changes. Default: it stays, by naming the logger
   explicitly.
4. Monkeypatching: check every patch in tests/, tests/helpers.py and
   tests/tools/ that targets a moved or renamed name, including names
   patched through another module (for example rp.ncp_parser.stream_eq
   and ncp_parser._load_graph). State for each how it stays effective: the
   patch must still change the code that actually runs.
5. No change in iteration order, float operations, rounding or
   exception types.
6. tests/test_rao_frozen_imports.py: list which frozen names are touched.

ARCHITECTURE TEST
- PRIVATE_EXCEPTIONS, CYCLE_EXCEPTIONS and STAGE_EXCEPTIONS become empty;
  READER_EXCEPTIONS goes from 11 to 10 entries. If any entry must stay,
  say which and why.
- Add a rule for network_model: it imports only the standard library,
  data_model, and third-party libraries it needs (list them).
- Add the new reader module to READERS and, if it imports rdflib, to the
  importer baseline, because the code moved there. Remove baseline
  entries that no longer occur. No other entry may be added.

WHAT TO WRITE IN CHAT (then stop)
1. Result of the starting point checks.
2. A table of all distinct helpers behind the 59 entries: old name and
   module, new name and module, moved or renamed, importing modules.
3. The new modules: name, contents, imports.
4. How each of the 3 cycles is removed.
5. Constraints 1-6, with file:line references. Constraint 1 as a table.
6. Every test and tool file that changes, with the kind of change.
7. New and changed tests, and how the new ones fail first.
8. The exception lists after the step.
9. Anything that cannot move without a behaviour change. List it; do not
   move it.
10. Estimated size, and whether the step should be split into two
    commits (for example milp side and reader side).
