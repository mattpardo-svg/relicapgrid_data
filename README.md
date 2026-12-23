Two jobs in one go. Do not run the full suite or the golden gate. Do not
stop between the jobs unless something contradicts this task. All earlier
rules still apply.

JOB 1: COMMIT PART A
On feature/shared-helpers, stage all part A changes and the new files (not
.vscode/) and commit with the message:
"Move shared network and calculation helpers to neutral modules"
Then create the next branch: git switch -c feature/ncp-graph

JOB 2: PART B, reader helpers. Implement it, do not commit.
1. New module src/rao/pre_milp/ncp_graph.py with the contents from your
   plan: load_graph and the pooled loading, PooledFiles, PooledGraph,
   namespace and legacy shift-key conversion, run_cached, RUN_CACHE, frag,
   ncp_id, id_key, iso_to_hhmmz, the duration parser,
   parse_reaction_time_minutes, enum_token, eq_terms, eq_value,
   eq_subjects_of_type, generator_of_unit, OTHER_RESOURCES, NC, CIM,
   CIM100, CIM16, LEGACY_NCP_NAMESPACES. It must not import ncp_parser.
   Bodies stay identical except for renamed calls. No aliases or wrappers
   at the old location.
2. graph_cache, load_eq_graph and its stream_eq binding stay in
   ncp_parser. graph_cache uses ncp_graph.RUN_CACHE. There is one cache.
3. The moved code logs with logging.getLogger("pre_milp.ncp_parser").
4. Imports: ncp_parser and the other readers import what they use by name,
   which keeps the diff small. Two exceptions: ncp_parser calls
   ncp_graph.load_graph(...) and the adapter package calls
   ncp_graph.ncp_id(...) through the module, so that test patches stay
   effective.
5. No code or test may reach a moved name through ncp_parser. Search all
   tracked Python files, including tools/ and patch targets written as
   strings. If run_pipeline.py needs a moved name, stop and report.
6. ae_switches imports from ncp_graph at the top of the file; its deferred
   imports disappear.
7. tests/test_rao_input_port.py: the check that looks for
   ncp_parser.ncp_id must now look for ncp_graph.ncp_id, in the scanner
   and in its own test. Otherwise it would pass without checking anything.
8. tests/test_rao_architecture.py: PRIVATE_EXCEPTIONS and CYCLE_EXCEPTIONS
   become empty. Add pre_milp.ncp_graph to READERS and
   ("rdflib", "pre_milp.ncp_graph") to LIBRARY_IMPORTERS. Remove stale
   entries. No other additions.
9. New tests: at most four small cases, fail-first (one shared cache
   across two readers, nested cache restored). Existing tests change only
   in imports, calls and patch targets.
10. Docs: decision 230 and one short CHANGELOG entry, plus the module list
    in docs/README.md. Do not edit any other document.

CHECKS
- pytest --collect-only -q must finish without errors.
- Run test_rao_architecture, test_rao_input_port, test_rao_graph_cache,
  test_rao_ncp_parser, test_rao_exception_logging,
  test_rao_cgmes_ncp_adapter, test_rao_shared_helpers and
  test_rao_frozen_imports, one file at a time. If one takes longer than
  5 minutes, stop it and name it.
- git grep: no old name left in code or tests.
- Compare the old and new bodies of the moved functions.

SHORT REPORT (one screen), then stop
Commit id of part A; collected test total; test results per file; body
comparison (only the differences); sizes of the exception lists;
git diff --stat; deviations.
