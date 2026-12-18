TASK: Step 3a, phase 1 of 2: plan only. Read the code and write a plan in
chat, then STOP. Do not change any file in this phase.

RULES (apply to this phase and the next)
- Never open, list or read input/, output/ or logs/ (non-public data).
  Nothing from them in code, tests, docs or logs.
- No subagents. Do not run the full test suite or the golden gate; they
  are run separately in a terminal.
- Refactoring only: no behaviour change. The golden gate must show
  0 differences. Never change a golden file to make a test pass.
- Existing tests must pass unchanged. If an existing test would need a
  change, stop and report instead.
- New tests are named tests/test_rao_*.py, use only tests/fixtures or
  small synthetic data, are written fail-first, and test code, never
  document content.
- No personal, company, tool or model names anywhere in the repository,
  branch names or commit messages.
- Comments short, describing the current code only. Decision history goes
  to docs/DECISIONS.md; a short entry goes to docs/CHANGELOG.md.
- If findings contradict this task, stop and report instead of improvising.

STARTING POINT
1. git branch --show-current must be feature/rao-inputs, and
   git log -1 --format=%h must be f7cffe9. git status --short may show
   only .vscode/. If not, stop.
2. Create branch feature/input-port from there (git switch -c). Do not
   commit in this phase.

BACKGROUND
Step 2 added src/rao/rao_inputs.py (RaoInputs, a frozen format-neutral
container; not used yet). Later a second input pair (UCTE-DEF + CRAC) will
be added next to CGMES + NCP. A run uses exactly one pair. To prepare for
that, all input file reading moves behind an input port.

Agreed design (record it as decision 225 in phase 2):
- The core defines a port: a typing.Protocol named InputSource in a new
  module src/rao/input_port.py. It imports only standard library,
  typing, data_model and rao_inputs.
- The CGMES + NCP adapter implements it: a new package
  src/rao/input_adapters/ with module cgmes_ncp.py and a class
  CgmesNcpInputSource. All CGMES and NCP file access for the moved reads
  happens inside the adapter (through the existing loader and parser
  modules, which stay where they are and stay unchanged).
- The calculation keeps the order of the steps. main() calls the port
  methods at exactly the points where today's code reads the files. The
  adapter never calls back into the calculation.
- main() is the only place that names the concrete adapter class. No
  module other than run_pipeline.py imports input_adapters.
- RA types are read only when enabled in ra_types, as today (the parse
  calls stay behind the same enable_* conditions, in main).
- The duplicate-id check over all pooled NCP files stays as it is
  (it runs for all RA types, as today).
- Network-derived maps that the calculation itself uses (for example
  branch_mrid_to_name, the branch/tap changer/generating unit dicts,
  generator_id_by_unit_mrid, generators_by_unit_mrid) stay in the
  calculation. Maps that only the NCP parsers need (static PATL, one-side
  and phase-transformer maps, equipment type maps, TapChanger map,
  CurrentLimit side map, machine-unit map, operators) move into the
  adapter.
- RaoInputs is not used in 3a. In 3a the port methods return the existing
  types (lists of PST, RDUnit, PowerBid, ...). The final shape of
  RaoInputs is decided in step 3b.

SCOPE OF 3a: THE EARLY READS
In main() of src/rao/run_pipeline.py, the reads from finding the CGM zip
up to the end of RA parsing (today roughly lines 914 to 1183):
- finding the CGM zip and load_cgm;
- extracting the CGM zip, finding EQ files, EQ maps (machine units,
  TapChanger map, CurrentLimit side map, control-area unit caching);
- finding and extracting the NCP zip, the Organisation file, the TSO name
  map, NCP file classification and pooling, check_unique_ids;
- the NCP time-series spans used to choose the run time;
- unmatched RA reference warnings, unsupported SIS warnings, topology RA
  notes;
- parsing assessed elements, contingencies, PSTs, RD units and bids, CT
  remedial actions and bids, HVDC units and groups.

NOT IN 3a (step 3b, stay where they are): bidding zones, control-area
units, zones from control areas, GLSK, unit costs, RA groups, the HVDC
EQ description warning, curative PST tap bounds. Calculation steps stay in
main(): initial load flow, run folder opening, 3-winding PST exclusion,
check_unique_pst_rows, bid filter, log_unresolved, inventory, everything
after the reads.

CONSTRAINTS FOR 0 DIFFERENCES (the plan must show how each is kept)
1. Order. Every file read, log line, warning and run_profile.mark call
   happens in the same order as today. Nothing is read or parsed earlier
   than today; in particular no NCP or EQ parsing before the initial load
   flow (PST r0 and component data come from the network).
2. Run-scoped state. All adapter calls run inside the same graph_cache()
   and run_time_scope() as today. START_HOUR and the run time context are
   set at the same point as today, before any time-point reader. The
   adapter may compute the run-time spans, but main() sets START_HOUR.
   log_summary.reset_once() stays where it is.
3. Same objects. Lists returned by the adapter are the objects the
   calculation uses and mutates in place (drop_unusable_bids, pst_list[:]
   and similar). The adapter keeps no copies and no references it uses
   later.
4. Failure location. _open_run_folder is still called right after the
   network is loaded, so failures land in the same log file as today.
5. Names tests patch on run_pipeline stay available and effective:
   INPUT_DIR (main reads it at call time and passes the folder to the
   adapter; the adapter binds no folder at import), cgmes_loader,
   glsk_resolver, ncp_parser, ct_units, _find_unique_zip_by_prefix (if it
   moves, run_pipeline must still expose it under the same name).
   Loader and parser functions are called module-qualified (for example
   ncp_parser.parse_psts(...), cgmes_loader.load_cgm(
   cgm_zip_override=...)), never through from-imports, so module-level
   patches still reach them.
6. Logger names. Check whether the log format or any test (caplog
   filters, logger names) depends on the name "run_pipeline" for the
   lines that move. If yes, the moved lines keep that logger name. Report
   what you found.
7. Extraction folders (input/_extracted_cgm, input/_extracted_ncp) keep
   the same paths and are cleared at the same points.

TESTS TO ADD IN PHASE 2 (plan them now)
- tests/test_rao_input_port.py:
  a) input_port.py imports nothing outside standard library, typing,
     data_model and rao_inputs (ast check, like test_rao_rao_inputs.py);
  b) CgmesNcpInputSource provides every InputSource method with matching
     parameter names;
  c) no module in src/ except run_pipeline.py imports input_adapters
     (ast check over src/);
  d) run_pipeline.py no longer calls the moved readers directly (ast
     check: no calls to cgmes_loader.load_cgm, the moved ncp_parser.parse_*
     functions, extract_ncp_zip, classify_extracted_ncp_files and the
     other moved readers outside the adapter).
- tests/test_rao_cgmes_ncp_adapter.py: on the tests/fixtures inputs, the
  adapter methods return the same data as the direct loader and parser
  calls (compare the parsed objects). Fail-first.

WHAT TO WRITE IN CHAT (then stop)
1. Result of the starting point checks.
2. The InputSource method list: name, parameters, return type, one line
   each, in the order main() will call them.
3. A table: today's main() lines -> port method or "stays in main",
   with the reason for each block that stays.
4. Which helper functions move into the adapter (name, from where).
5. How each of constraints 1-7 is kept, one or two lines each, with
   file:line references. Constraint 6: what you found.
6. The run_pipeline names kept only so that tests can patch them.
7. The new tests (names and what each checks).
8. Anything in the scope that cannot be moved without a behaviour
   change. List it; do not move it.
9. Estimated size: files touched, lines added and removed.
