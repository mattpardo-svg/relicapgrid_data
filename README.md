Plan approved, including the updated parts. Implement phase 2.

Clarification: if today's loop fills rd_list_by_tso (or any other
per-TSO structure main() uses later), the loop method returns it in
ElementsAndActions and main() binds that exact object. If main() only
initializes it and fills it elsewhere, keep it in main(). Report which
case applies.

Order of work:
1. Write the new tests first. Run them and show that they fail for the
   expected reason (missing module, class or method).
2. Add src/rao/input_port.py (InputSource, ElementsAndActions) and
   src/rao/input_adapters/__init__.py and cgmes_ncp.py.
3. Rewire main() as planned. Do not change any existing test.
4. Run the new tests and the existing tests that touch the moved code
   (at least: graph_cache, ncp_loader, ncp_pools, output_folder,
   text_encoding, run_time, ct_pipeline, ac_convergence_loop,
   run_pipeline_end_to_end, exception_logging, resource_lifecycle,
   frozen_imports). Do not run the full suite or the golden gate.
5. docs/DECISIONS.md: add decision 225 under the "Input model" heading
   (what was agreed, the transitional exceptions: zip discovery and zip
   paths in main() until the input-format switch, adapter-only
   accessors until step 3b). docs/CHANGELOG.md: short entry at the top,
   same style as the previous entry. Update the coverage document only
   where the plan said.
6. git diff --check must print nothing.

Do not commit. When done, write in chat:
- fail-first evidence (test names and failure reasons);
- the result of step 4 (passed/failed counts per file);
- git diff --stat;
- the full text of src/rao/input_port.py;
- the InputSource method list as implemented;
- the rd_list_by_tso answer;
- any deviation from the plan, with the reason.
Then stop.
