TASK: Step 4, phase 1 of 2: plan only. Read the code and write a plan in
chat, then STOP. Do not change any file in this phase.

RULES (apply to this phase and the next)
- Never open, list or read input/, output/ or logs/ (non-public data).
  Nothing from them in code, tests, docs or logs.
- No subagents. Do not run the full test suite or the golden gate; they
  are run separately in a terminal.
- Refactoring only: no behaviour change. The golden gate must show
  0 differences. Never change a golden file to make a test pass.
- Code is moved, not copied: after this step each piece of logic exists
  exactly once. A function may stay at its old location only as a thin
  wrapper that calls the single implementation, with no logic of its
  own; list every such wrapper. No module outside src/rao/input_adapters/
  may import input_adapters (run_pipeline.py excepted, as today).
- Tests: the boundary tests added in the input-port steps
  (tests/test_rao_input_port.py, tests/test_rao_cgmes_ncp_adapter.py,
  tests/test_rao_input_port_late_reads.py) may change where this step
  changes the port. Any other existing test may change only its call
  site or import path, with identical assertions; list each one in the
  plan for approval. Anything more: stop and report.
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
1. git branch --show-current must be feature/input-port-late, and
   git log -1 --format=%h must be 46aa15d. git status --short may show
   only .vscode/. If not, stop.
2. Create branch feature/network-maps from there (git switch -c).
   Do not commit in this phase.

BACKGROUND
Decisions 225 and 226: all input file reading goes through the port
src/rao/input_port.py (InputSource), implemented by
src/rao/input_adapters/cgmes_ncp.py (CgmesNcpInputSource). main() keeps
the order of the steps and calls the port at today's points.
A second input pair (UCTE-DEF network + CRAC file) will later get its own
adapter. Network element ids are mRIDs today only because the CGMES
import uses source-for-iidm-id=mRID; with UCTE they are UCTE codes.
Goal of this step: the calculation contains no CGMES-specific network
access. Everything that reads CGMES-only network content (columns or
properties named CGMES.*, CGMES class names, CGMES id normalisation such
as ncp_parser.ncp_id) moves into the adapter, behind port methods.

EXPECTED FINDINGS (verify each one before relying on it; report any
that is wrong)
a) run_pipeline.py about lines 951-963 builds generators_by_unit_mrid and
   generator_id_by_unit_mrid from the CGMES.GeneratingUnit column, with
   ncp_parser.ncp_id key normalisation, inside a try/except with an
   empty-map fallback. These maps are used only to pass them back into
   port methods (read_elements_and_actions, read_glsk, read_unit_costs).
b) ct_units.read_generator_table (about ct_units.py:370-389, called from
   run_pipeline.py about :1102) reads CGMES.GeneratingUnit and
   CGMES.originalClass; EXCLUDED_GENERATOR_CLASSES (ct_units.py:39) is
   compared with the class at about :407.
c) hvdc_units.py about :226-266 reads CGMES.originalClass for one warning
   and stores an original_class value that nothing reads.
d) No other module outside the adapter and pre_milp/cgmes_loader.py reads
   CGMES.* network content.
e) network.case_date (run_pipeline.py about :919 and :986) is a standard
   pypowsybl network attribute, not CGMES-specific.
f) tap_changer_dict, cgm_equipment_mrids, branch_mrid_to_name and
   generating_unit_dict are built from neutral network tables.

SCOPE
1. Unit maps (a): the adapter builds them. A new port method is called
   by main() at exactly today's point (same position relative to the
   initial load flow, log_summary.reset_once() and extract_network), with
   the same iteration order, the same last-wins behaviour, the same ncp_id
   normalisation and the same empty-map fallback and logging on error.
   If the maps are used only to pass them back to the adapter, the
   adapter keeps them and the port parameters generators_by_unit and
   generator_id_by_unit are removed. If the calculation uses them for
   anything else, report where and propose a format-neutral return value.
2. Countertrade generator table (b): the CGMES column reads and the CGMES
   class comparison move into the adapter. A port method, called at
   today's point, returns format-neutral rows. Propose the row shape:
   preferably the existing CtGenerator objects with the class replaced by
   a neutral flag (for example excluded from countertrade), so that no
   CGMES class name remains in the calculation. List the tests this
   affects and whether their assertions can stay identical.
3. HVDC class check (c): the CGMES class lookup moves into the adapter;
   the warning stays where it is, with the same text, level, order and
   conditions (same pattern as the HVDC description split of decision
   226). Remove the unread original_class value only if you confirm
   that no code, test or output reads it.
4. Not in scope: case_date if (e) holds; tap_changer_dict,
   cgm_equipment_mrids and the other neutral maps (they stay as they are,
   and their port parameters stay); splitting cgmes_loader.py; deleting
   dead variables such as branch_dict. Report anything else CGMES-specific
   you find outside the adapter, but do not move it.

CONSTRAINTS FOR 0 DIFFERENCES (the plan must show how each is kept)
1. Every port call happens at today's point. No map is built earlier or
   later than today relative to load flows, network updates and
   log_summary.reset_once().
2. Same iteration order, same duplicates handling, same key
   normalisation, same exception handling and fallbacks.
3. Same log records (logger name, level, text, order); moved messages
   keep the logger name "run_pipeline" or their current logger name.
4. Names that tests patch keep working (check every monkeypatch that
   targets a moved function, for example in tests/helpers.py and the
   countertrade and HVDC tests) and calls stay module-qualified.
5. Returned objects are the ones the calculation uses; the adapter keeps
   no copies it uses later.

TESTS TO PLAN
- Adapter equivalence on tests/fixtures for each new port method against
  today's computation (fail-first).
- A boundary test: no source file outside src/rao/input_adapters/ and
  src/rao/pre_milp/cgmes_loader.py contains a CGMES.* network column or
  property access or a call to ncp_parser.ncp_id (ast or text check;
  define exactly what it matches).
- Extend the port tests for the new and removed parameters.
- An order test: the new port calls happen at today's points relative to
  the initial load flow, log_summary.reset_once() and extract_network.

WHAT TO WRITE IN CHAT (then stop)
1. Result of the starting point checks.
2. Expected findings a-f: confirmed or wrong, with file:line.
3. New and changed InputSource methods: name, parameters, return type,
   the main() line where each is called and the condition around it.
4. A table: today's code -> new location, plus every wrapper left behind.
5. How each of constraints 1-5 is kept, with file:line references.
6. Every existing test that changes, with the exact kind of change.
7. The new and extended tests.
8. Anything CGMES-specific outside the adapter that stays, with the reason.
9. Estimated size: files touched, lines added and removed.
