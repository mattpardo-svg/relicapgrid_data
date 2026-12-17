TASK: Add a new, format-neutral input container called RaoInputs. It is
only ADDED in this task: no existing code may use it or be changed.
Work on a new branch. Do NOT commit. Do NOT run the full test suite or the
gate (they are run separately afterwards).

Repository folder: C:\dev\rao_prototype_gitlab
Python: always .venv\Scripts\python.exe (never pytest.exe or a global python)

=====================================================================
RULES
=====================================================================
R1. Never open, list or read input/, output/ or logs/, or anything inside
    them. Nothing from them in code, tests, docs or logs.
R2. Tests: file name test_rao_*.py; only synthetic objects built in the
    test or tests/fixtures. Tests test code, never document content.
    Keep tests compact (pytest.mark.parametrize where useful).
R3. Fail-first: run the new test file before the new module exists and
    confirm it fails; then add the module and confirm it passes. Report
    both results.
R4. Do not change any existing file under src/ or tests/. The only
    existing files you may change are docs/DECISIONS.md and
    docs/CHANGELOG.md (append only).
R5. No new tools or packages; requirements.txt unchanged.
R6. Code comments short, describing the current code only. No decision
    history in comments.
R7. No personal, company, tool or product names anywhere in the repo.
R8. No subagents, no browser code. Work sequentially.
R9. If anything in this task contradicts what you find in the code, STOP
    and report instead of improvising.
R10. Targeted test runs only, each under 10 minutes.

=====================================================================
STEP 1 - BRANCH
=====================================================================
1. git status --porcelain must list nothing except .vscode/.
2. git branch --show-current must be feature/review-fixes.
3. git switch -c feature/rao-inputs

=====================================================================
STEP 2 - READ FIRST (no changes)
=====================================================================
Find the return type of each producer below in the current code (file,
function, line) and write the list to C:\dev\gate_runs\step2_types.txt:
- scenario time: network.case_date in run_pipeline.main; run timestamp:
  run_time.choose_run_time (the "HHMMZ" string)
- TSO names: tso_name_resolver.build_tso_name_map; TSO EICs: the tso_eic
  mapping built in run_pipeline.main
- parse_contingencies, parse_assessed_elements (after
  exclude_without_usable_patl), parse_psts, build_pst_tap_bounds_curative,
  parse_rd_units, parse_power_bids, glsk_resolver.resolve_glsk,
  parse_unit_costs, parse_ra_groups
- ct_units.parse_ct_remedial_actions (RAs and bids),
  ct_units.parse_bidding_zones, and the zone-to-unit result used by
  run_pipeline.main for countertrade (resolve_zone_units or the step
  before CT weights; report which variable it is)
- parse_hvdc_units, parse_balanced_ra_groups
For each: the class or structure, and the module that defines the class.

=====================================================================
STEP 3 - TEST FIRST
=====================================================================
Create tests\test_rao_rao_inputs.py. It imports RaoInputs from the new
module rao_inputs (same import style as the other tests for modules in
src/rao, e.g. "import data_model"). Tests:
a. RaoInputs can be built from small synthetic objects for every field
   (use the real dataclasses from data_model where a field uses one; a
   minimal instance or an empty list/dict is enough), and every field
   value is returned unchanged (same object).
b. RaoInputs is frozen: assigning to a field raises
   dataclasses.FrozenInstanceError.
c. Every field is required (building without one raises TypeError).
d. The module rao_inputs imports no parsing or loading module: check with
   the ast module that its imports contain none of: pre_milp, ncp_parser,
   ncp_loader, ncp_header, cgmes_loader, ct_units, glsk_resolver,
   tso_name_resolver, rdflib, xml, pypowsybl.
Run it: it must fail (module missing). Report the result.

=====================================================================
STEP 4 - THE MODULE
=====================================================================
Create src\rao\rao_inputs.py with one frozen dataclass:

  @dataclass(frozen=True)
  class RaoInputs:

Fields, in this order and with these names (types from STEP 2; reuse the
existing classes from data_model):
  scenario_time            the network scenario time (datetime)
  timestamp                run timestamp, "HHMMZ"
  tso_names                {tso id: name}
  tso_eics                 {tso id: EIC}
  contingencies            list of Contingency
  assessed_elements        list of AssessedElement (usable PATL only)
  psts                     list of PST
  pst_tap_bounds_curative  {transformer id: (min tap, max tap)}
  rd_units                 list of RDUnit
  bids                     list of PowerBid (redispatch)
  glsk                     {RA id: {generator id: factor}}
  unit_costs               {generator id: unit cost object}
  ra_groups                {group id: group dict as returned today}
  ct_remedial_actions      list of CtRa
  ct_bids                  list of PowerBid (countertrade)
  ct_zones                 {zone id: zone object as returned today}
  ct_zone_units            zone-to-unit result found in STEP 2
  hvdc_units               list of HvdcUnit
  hvdc_groups              list of HvdcGroup

Rules for the module:
- One short class docstring: what RaoInputs is (input data after reading
  the input files, keyed by network element ids; filled by an input
  adapter; nothing in it is computed from a load flow).
- One short comment per field with its unit where it has one.
- Ids: fields keep the existing names (for example "mrid" inside the
  dataclasses); in RaoInputs every id means the network element id.
- Imports: dataclasses, datetime, typing, and data_model only. If a type
  from STEP 2 is defined in a parsing or loading module (for example the
  unit cost or zone classes), do NOT import it: annotate that field with
  a generic typing annotation (Mapping[str, Any] or Sequence[Any]) and
  list it in the report.
- No methods, no validation, no default values, no copying of inputs.
Run the new test file: it must pass. Report the result.

=====================================================================
STEP 5 - CHECKS
=====================================================================
1. git status --porcelain: only the new module, the new test file and the
   two docs (after STEP 6) may be listed, plus .vscode/.
2. Search src\ for "rao_inputs": the only hit must be the new module
   itself (nothing uses it yet).
3. Run these existing test files to confirm nothing is affected:
   tests\test_rao_data_model*.py (whatever exists) and the new file.

=====================================================================
STEP 6 - DOCS
=====================================================================
docs/DECISIONS.md, one new numbered entry at the end, "Input model":
- Input files are read once by an input adapter per input pair (CGMES +
  NCP today); the adapter returns the loaded network and RaoInputs; the
  calculation never reads an input file afterwards.
- RaoInputs reuses the existing dataclasses; the field name "mrid" means
  the network element id.
- Format preprocessing (id resolution, time-series values for the run
  timestamp, format checks) belongs to the adapter; preprocessing that
  needs the network or a load flow belongs to the calculation.
- Dependencies point inward: the calculation does not import an adapter.
docs/CHANGELOG.md: one short dated entry "RaoInputs input container
added (not used yet)".

=====================================================================
STEP 7 - STOP AND REPORT (do not commit)
=====================================================================
1. The STEP 2 type list (or the path of step2_types.txt).
2. Fail-first result (fail before / pass after).
3. Fields that use a generic annotation, and why.
4. Results of STEP 5.
5. Write: git diff > C:\dev\gate_runs\step2_diff.txt and the full text of
   the two new files to C:\dev\gate_runs\step2_new_files.txt.
Show the report in chat.
