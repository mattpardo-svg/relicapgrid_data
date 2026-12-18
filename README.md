TASK: Step 3b, phase 1 of 2: plan only. Read the code and write a plan in
chat, then STOP. Do not change any file in this phase.

RULES (apply to this phase and the next)
- Never open, list or read input/, output/ or logs/ (non-public data).
  Nothing from them in code, tests, docs or logs.
- No subagents. Do not run the full test suite or the golden gate; they
  are run separately in a terminal.
- Refactoring only: no behaviour change. The golden gate must show
  0 differences. Never change a golden file to make a test pass.
- Existing tests must pass unchanged. Exception: the tests added in
  step 3a (tests/test_rao_input_port.py, tests/test_rao_cgmes_ncp_adapter.py)
  may be extended where 3b changes the boundary they check (for example
  removing the allow-list for deferred reads). Any other existing test
  that would need a change: stop and report.
- New tests are named tests/test_rao_*.py, use only tests/fixtures or
  small synthetic data, are written fail-first, and test code, never
  document content.
- No personal, company, tool or model names anywhere in the repository,
  branch names or commit messages.
- Comments short, describing the current code only. Decision history goes
  to docs/DECISIONS.md (new entries only; never reword an existing
  decision); a short entry goes to docs/CHANGELOG.md.
- If findings contradict this task, stop and report instead of improvising.

STARTING POINT
1. git branch --show-current must be feature/input-port, and
   git log -1 --format=%h must be 8033ac3. git status --short may show
   only .vscode/. If not, stop.
2. Create branch feature/input-port-late from there (git switch -c).
   Do not commit in this phase.

BACKGROUND
Step 3a (decision 225) added the port src/rao/input_port.py (InputSource,
ElementsAndActions) and the adapter src/rao/input_adapters/cgmes_ncp.py
(CgmesNcpInputSource). main() calls the port at today's points; the
calculation keeps the order of the steps. The late, conditional reads
still run in main() through eight temporary *_for_deferred_reads
accessors on the adapter, marked "used until step 3b".
Step 3b moves those late reads behind the port and removes the accessors.

SCOPE OF 3b: THE LATE READS (stay at today's points and conditions)
- countertrade zones: bidding zones from the Organisation/CD file, or,
  without it, zones from control areas in the EQ files; control-area
  units; the tso-of-zone mapping and the "no Organisation file" flag;
- GLSK resolution;
- unit costs;
- RA groups;
- the HVDC EQ description warning;
- curative PST tap bounds (raw bounds only; the fallback to operating
  bounds stays in the calculation);
- any other read that still uses a *_for_deferred_reads accessor.

STAYS IN THE CALCULATION: bid filter, rd_inputs gate, CT zone unit
resolution from network state (resolve_zone_units, read_generator_table),
CT weights, HVDC structure validation, the curative-bounds fallback,
everything after the reads. GUI upload checks stay unchanged.

DESIGN RULES (same as 3a)
- Port methods have format-neutral parameters and return values: ids,
  domain objects, dicts and the timestamp. No file paths, file groups,
  pools, graphs, EQ directories or Organisation paths in the port.
- main() calls each new port method at exactly today's point, behind
  exactly today's conditions (enable flags, enable_rd or ct_inputs,
  rd_inputs_required, ENABLE_NX and the per-ra_types gates). Reads that
  are skipped today stay skipped.
- Inputs that come from the calculation are passed in: for example the
  RD units that survived the bid filter (GLSK must be resolved on the
  post-filter RD list, before CT units are appended, as today), the
  usable HVDC units, the CT actions that survived the filter, the
  generator id maps.
- Format-specific choices stay inside the adapter (for example: CD file
  present -> bidding zones, otherwise control areas from EQ).
- If an existing function mixes a format-specific read with calculation
  logic (for example the HVDC description warning), split it so that
  the read sits in the adapter and the rest stays where it is. Report
  every split.
- All eight *_for_deferred_reads accessors are removed. No replacement
  accessor exposes paths, pools, file groups, operators or maps.

CONSTRAINTS FOR 0 DIFFERENCES (the plan must show how each is kept)
1. Order: every read, log line, warning and run_profile.mark call stays
   in today's order. Keep sorted file-group order, pool order, dict
   insertion order and the RD-then-CT append order.
2. Errors: each read fails or warns at the same point and in the same
   way as today (for example a negative unit cost still raises only when
   today's gate reaches the unit-cost read).
3. Run-scoped state: all calls inside the same graph_cache() and
   run_time_scope(); START_HOUR and the run time are set as today.
4. Same objects: returned lists and dicts are the objects the
   calculation uses; the adapter keeps no copies it uses later.
5. Patched names: names tests patch on run_pipeline stay available and
   effective (INPUT_DIR, cgmes_loader, glsk_resolver, ncp_parser,
   ct_units, _find_unique_zip_by_prefix). Calls stay module-qualified.
   Check every patch in the tests that targets a moved read (for example
   rp.glsk_resolver.resolve_glsk in tests/helpers.py and
   tests/test_rao_ct_modes.py, ct_units.read_generator_table in
   tests/test_rao_ct_pipeline.py) and say how it stays effective.
6. Logger names: moved driver messages keep the logger name
   "run_pipeline".

RAOINPUTS (decision needed, do not decide)
RaoInputs (src/rao/rao_inputs.py, decision 224) was meant as one
container returned by the adapter. With the port design of decision 225
the data arrives in several port calls at different points. Report:
a) whether anything uses RaoInputs or could use it after 3b;
b) options with pros and cons, at least: remove RaoInputs and its test;
   keep it unchanged; reshape it (for example as the type of a test-only
   "read everything" helper for a later equivalence test between two
   input formats). Say which fields would change in each option.
Do not change rao_inputs.py in this phase.

TESTS TO PLAN
- Extend the 3a boundary tests: run_pipeline.py calls none of the moved
  readers directly (remove the 3b allow-list); no *_for_deferred_reads
  name exists anywhere in src/; the port has no path, pool or file-group
  parameters.
- Adapter equivalence on tests/fixtures for each new port method against
  the direct reader calls (include CT with and without an Organisation
  file, GLSK, unit costs, RA groups, curative bounds, HVDC description
  warning). Fail-first.
- Gate tests: reads skipped today are still skipped (for example no
  unit-cost read in a PST-only run; no curative-bounds read with N-X
  off).
- Log-record order test across the moved late reads.

WHAT TO WRITE IN CHAT (then stop)
1. Result of the starting point checks.
2. New InputSource methods: name, parameters, return type, one line each,
   in call order, with the main() line where each is called and the
   condition around it.
3. A table: today's main() lines -> port method or "stays in main",
   with the reason for each block that stays.
4. Every split function (name, what moves, what stays).
5. How each of constraints 1-6 is kept, with file:line references.
6. Accessor removal: each accessor and what replaces its use.
7. The RaoInputs report (a and b).
8. The new and extended tests (names and what each checks).
9. Anything in scope that cannot move without a behaviour change. List
   it; do not move it.
10. Estimated size: files touched, lines added and removed.
