TASK: Step 5, phase 1 of 2: plan only. Read the code and write a plan in
chat, then STOP. Do not change any file in this phase.

RULES (apply to this phase and the next)
- Never open, list or read input/, output/ or logs/ (non-public data).
  Nothing from them in code, tests, docs or logs.
- No subagents. Do not run the full test suite or the golden gate; they
  are run separately in a terminal.
- This step adds tests only. No production code changes at all. If a
  rule cannot pass without a production change, do not change the code:
  record the violation as a known exception (see below) and report it.
- Existing tests stay unchanged.
- New tests go in one new module, tests/test_rao_architecture.py, use
  only static analysis of the source (ast, file listing of src/), and
  test code, never document content.
- No personal, company, tool or model names anywhere in the repository,
  branch names or commit messages.
- Comments short, describing the current code only. Decision history goes
  to docs/DECISIONS.md (new entries only; never reword an existing
  decision); a short entry goes to docs/CHANGELOG.md (no run status).
- If findings contradict this task, stop and report instead of improvising.

STARTING POINT
1. git branch --show-current must be feature/network-maps, and
   git log -1 --format=%h must be 589fc44. git status --short may show
   only .vscode/. If not, stop.
2. Create branch feature/architecture-test from there (git switch -c).
   Do not commit in this phase.

BACKGROUND
Decisions 224-227: input files are read only through the port
src/rao/input_port.py (InputSource), implemented by the CGMES + NCP
adapter in src/rao/input_adapters/. The calculation keeps the order of
the steps and does not depend on the input format. A second input pair
(UCTE-DEF + CRAC) will later get its own adapter.
This step adds an architecture test that locks these rules, so a later
change cannot quietly break them. It runs with the normal test suite.
A later clean-up step will break the remaining import cycles and replace
cross-module private imports with public helpers.

KNOWN EXCEPTIONS (ratchet)
Rules that today's code does not fully meet get an explicit list of
known exceptions in the test module: exact entries (importing module,
imported module and name, or file and line-independent identifier), each
with a one-line reason. The test fails when
  a) a violation appears that is not in the list, or
  b) a listed exception no longer occurs (so the list must be shortened
     in the same change that fixes it).
Entries must be stable against unrelated edits (no line numbers).

RULES TO PLAN (verify each against today's code; for each one say:
holds already, or holds with N known exceptions, listing them)
1. Adapter boundary: no module in src/ imports input_adapters, except
   run_pipeline.py (which constructs the adapter) and modules inside
   src/rao/input_adapters/.
2. Port purity: input_port.py imports only the standard library, typing
   and data_model.
3. Format-specific readers: the modules that read input files or parse
   input formats (for example ncp_loader, ncp_parser, ncp_header,
   tso_name_resolver, cgm_namespaces, rdflib, xml parsers) are imported
   only by the adapter package, by other reader modules, by the modules
   that still hold reader functions (list them, for example ct_units,
   hvdc_units, glsk_resolver, cgmes_loader), and by the GUI upload
   validation. Determine the actual list from the code and propose the
   rule; list every other importer as a known exception.
4. CGMES content: no string literal starting with "CGMES." outside
   src/rao/input_adapters/ and pre_milp/cgmes_loader.py. If an existing
   test already enforces this exactly, do not duplicate it; say which.
5. Stage direction: modules in pre_milp/ do not import milp/ or
   post_milp/; modules in milp/ do not import post_milp/; data_model
   imports no other project module; cross-cutting modules (run_profile,
   text_encoding, log helpers) import no stage module. List today's
   violations as known exceptions.
6. Import cycles: no module-level import cycles between project modules.
   Function-level imports that form a cycle: list each as a known
   exception.
7. Private cross-module imports: importing a name starting with "_" from
   another project module. List all of today's cases as known
   exceptions.
8. pypowsybl and rdflib imports: list the modules that import each today
   and lock that list (no new importers).
9. The GUI (src/app.py, src/rao_pages/) imports no calculation module
   except the ones it uses today; list them and lock the list.
Propose any further rule you consider important for the design, with
the reason, but mark it optional.

EXISTING BOUNDARY TESTS
tests/test_rao_input_port.py, tests/test_rao_cgmes_ncp_adapter.py and
tests/test_rao_input_port_late_reads.py already check parts of rules 1,
2 and 4. Do not duplicate an identical check; reference it in the plan.
Overlaps are resolved later in a test audit, not in this step.

WHAT TO WRITE IN CHAT (then stop)
1. Result of the starting point checks.
2. For each rule 1-9: holds or not, the exact known exceptions (with
   reason), and how the test detects it (what it parses and matches).
3. How the known-exception lists are structured and checked (both
   directions a and b).
4. Which existing tests already cover which rule.
5. The list of test functions planned, and how each is shown to fail
   first (for example on a small synthetic source tree in tmp_path that
   violates the rule).
6. Optional extra rules, with reasons.
7. Estimated size.
