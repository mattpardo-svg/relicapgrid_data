Read only. Do not change any file and do not run any test.
Never open, list or read input/, output/ or logs/ (reading code that
refers to these paths is allowed).

1. In tests/tools/golden/run_gate.py (and anything it calls for the
   suite stage): are test files run in parallel? How many at once?
2. In tests/test_rao_cgmes_ncp_adapter.py, tests/test_rao_input_port.py
   and tests/test_rao_input_port_late_reads.py: does any test write to,
   clear or extract into a fixed folder shared with other tests or the
   pipeline (for example the input folder, input/_extracted_cgm,
   input/_extracted_ncp, output/, logs/, or a fixed path under tests/)
   instead of pytest's tmp_path? Also check the extraction calls inside
   the adapter that these tests trigger: which folder do they use in the
   tests?
3. Do test_rao_run_pipeline_end_to_end.py, test_rao_single_pass.py and
   test_rao_standard_mock.py use any of the same folders?
Answer with file:line references, then stop.
