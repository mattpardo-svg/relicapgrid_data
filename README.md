Plan approved with these changes. Then implement phase 2.

1. RaoInputs: remove src/rao/rao_inputs.py and tests/test_rao_rao_inputs.py
   (permitted exception for this step). Check first that nothing else
   imports rao_inputs; if anything does, stop and report.
   Record decision 226 under the "Input model" heading: the port methods
   of decision 225 replace the single RaoInputs container of decision
   224; the late reads go through the port at today's points and
   conditions; CtZone moves to data_model; the HVDC description read is
   split from its warning. Do not reword decision 224 or 225.
2. Naming: port methods that read input data start with read_. Rename
   resolve_glsk -> read_glsk and resolve_countertrade_zone_tsos ->
   read_countertrade_zone_tsos.

Order of work:
1. Write the new and extended tests first; run them and show they fail
   for the expected reason.
2. Implement as planned. Do not change any other existing test.
3. Run the new tests and the existing tests that touch the moved code
   (at least: input_port, cgmes_ncp_adapter, the new late-reads module,
   graph_cache, ncp_loader, ct_pipeline, ct_modes, ct_parser, ct_mock,
   glsk_resolver, hvdc_sensitivity, ncp_parser, ncp_leading_underscore,
   ac_convergence_loop, run_pipeline_end_to_end, frozen_imports,
   exception_logging, resource_lifecycle). Do not run the full suite or
   the golden gate.
4. docs/CHANGELOG.md: one short entry at the top, same style as the
   2026-12-18 entry: what changed, and one "Tests:" line with the count
   of new tests. No run status. Update docs/Spec_Coverage.md only for
   the rows of the moved reads.
5. git diff --check must print nothing.

Do not commit. When done, write in chat: fail-first evidence; focused
test results per file; git diff --stat plus the line counts of new
files; the full text of src/rao/input_port.py; any deviation from the
plan, with the reason. Then stop.
