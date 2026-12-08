Task: save the script below as fn_hash.py in the TEMP folder (not in the repository), run it from the repository root with the command below, and show the full output as plain text. Change nothing in the repository. Do not commit. Do not open input/, output/ or logs/. No explanation.

Run:
.venv\Scripts\python.exe $env:TEMP\fn_hash.py src/rao/pre_milp/lf_parameters.py src/app.py src/rao_pages/1_Main.py src/rao_pages/2_Load_Flow_Settings.py src/rao_pages/_gui_common.py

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
