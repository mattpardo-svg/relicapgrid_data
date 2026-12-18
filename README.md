Plan approved with two changes. Apply them, update the plan items they
affect (2, 3, 5, 7, 9), write the updated parts in chat, then stop. Do not
change any file yet.

Change 1 - temporary accessors are not part of the port.
InputSource contains only format-neutral methods. The temporary
*_for_deferred_reads accessors (operators, Organisation path, network
directory, pooled profiles, profile files, machine-unit map, TapChanger
map) exist only on CgmesNcpInputSource, each with the comment "used until
step 3b". main() may call them because it constructs the concrete adapter.
Test b) checks only the InputSource methods; add a check that no
*_for_deferred_reads name appears in input_port.py.

Change 2 - no file paths, file groups or per-TSO NCP file loops in the
port. A second input format has one action file, not per-TSO NCP files,
and must be able to implement the same port.
- The per-TSO file loop of today's run_pipeline.py:1085-1144 (headings,
  assessed elements with the PATL exclusion, contingencies, unsupported
  SIS warnings, topology notes, PSTs, RD units and bids, CT actions and
  bids, HVDC units and groups, ct_file_labels updates and list
  extension) moves into ONE adapter method, for example
  read_elements_and_actions(...). Inside it, the order of files, parse
  calls, headings, log lines and list extensions is exactly today's.
- main() passes what the loop needs from the calculation: the enable
  flags (or ra_types), the timestamp, ae_contingency_combination, the
  default bid price, warn_countertrade and the calculation-owned network
  dicts (tap_changer_dict, generating_unit_dict, generators_by_unit,
  branch ids). The enable conditions keep today's behaviour exactly.
- It returns a small frozen result object with the per-type lists
  (assessed elements, contingencies, PSTs, RD units, bids, CT actions,
  CT bids, HVDC units, HVDC groups) and ct_file_labels. The lists are the
  same objects that main() then mutates in place.
- extract_and_classify_actions returns no FileGroups or paths to the
  port caller. It returns only what the calculation uses (TSO names,
  Organisation-file presence). The file groups stay inside the adapter;
  main() reaches them for the 3b reads only through the temporary
  adapter-only accessors.
- Port method parameters contain no NCP file paths. Zip paths for
  load_network and the NCP extraction method stay allowed until the
  input-format switch step (decision 225).
- Before moving the loop, confirm that nothing calculation-owned happens
  inside it. If something does, stop and report.

Tests: replace the per-type read_* adapter tests with one test that
compares the result of the loop method with the direct parser calls on
the fixtures, type by type. Keep the log-record order test and the
pipeline order test; extend the order test to the moved loop.
