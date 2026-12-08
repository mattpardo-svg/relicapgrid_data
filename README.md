Task: save the script below exactly as fn_hash.py in the TEMP folder (not in the repository), then run the command below from the repository root and show the full output as plain text. Change nothing in the repository, do not commit, do not open input/, output/ or logs/. No explanation.

Run:
.venv\Scripts\python.exe $env:TEMP\fn_hash.py tests/conftest.py tests/helpers.py tests/test_rao_bid_default_price.py tests/test_rao_cgm_limits_and_combination.py tests/test_rao_ct_config.py tests/test_rao_ct_weighted_variables.py tests/test_rao_dc_mode.py tests/test_rao_doc_links.py tests/test_rao_golden_compare.py tests/test_rao_gui_outputs.py tests/test_rao_hvdc_gui_config.py tests/test_rao_lead_time_decision_point.py tests/test_rao_lf_parameters.py tests/test_rao_lf_profile.py tests/test_rao_milp_limit_factor.py tests/test_rao_ncp_legacy_blockers.py tests/test_rao_nx_contingency_selection.py tests/test_rao_nx_export_values.py tests/test_rao_nx_sensitivity_batches.py tests/test_rao_one_timestamp.py tests/test_rao_overload_tolerance.py tests/test_rao_run_pipeline.py tests/test_rao_sensitivity_guard_floor.py tests/test_rao_suite_independence.py tests/test_rao_tatl_fallback_factor.py tests/test_rao_text_encoding.py tests/tools/check_doc_links.py tests/tools/golden/compare_runs.py tests/tools/golden/fp_check.py tests/tools/golden/run_case.py

```python
import ast, hashlib, sys
from pathlib import Path
for name in sys.argv[1:]:
    p = Path(name)
    text = p.read_bytes().replace(b"\r\n", b"\n").decode("utf-8")
    lines = text.rstrip("\n").split("\n")
    tree = ast.parse(text)
    used = set()
    for node in tree.body:
        start = (node.decorator_list[0].lineno if getattr(node, "decorator_list", None) else node.lineno)
        end = node.end_lineno
        used.update(range(start, end + 1))
        label = getattr(node, "name", type(node).__name__ + str(start))
        body = "\n".join(l.rstrip() for l in lines[start - 1:end])
        print(f"{p.as_posix()}::{label} {start}-{end} {hashlib.sha1(body.encode()).hexdigest()[:8]}")
    rest = "\n".join(l.rstrip() for i, l in enumerate(lines, 1) if i not in used and l.strip())
    print(f"{p.as_posix()}::(blank/comments) {hashlib.sha1(rest.encode()).hexdigest()[:8]}")
```
