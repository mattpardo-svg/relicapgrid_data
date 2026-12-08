Task: save the script below exactly as $env:TEMP\rao_tree_hash.py (not inside the repository), run it from the repository root, and show me the full output as plain text. Do not change, create or delete any other file. Do not open input/, output/ or logs/. Do not commit. Do not explain the output.

Run: .venv\Scripts\python.exe $env:TEMP\rao_tree_hash.py

```python
import hashlib, sys
from collections import defaultdict
from pathlib import Path

REPO = Path.cwd()
SKIP_TOP = {".git", ".venv", "venv", "input", "output", "logs", "tmp", "use_cases"}
SKIP_ANY = {"__pycache__", ".pytest_cache", ".tmp", ".mypy_cache", ".ruff_cache", ".idea", ".vscode"}
BINARY = {".zip", ".png", ".jpg", ".jpeg", ".gif", ".ico", ".pdf", ".xlsx", ".docx", ".pkl", ".parquet"}

def wanted(p):
    parts = p.relative_to(REPO).parts
    if parts[0] in SKIP_TOP or set(parts) & SKIP_ANY:
        return False
    if any(x.startswith("_") and x.endswith("_gate") for x in parts):
        return False
    return p.is_file() and p.suffix not in {".pyc", ".pyo"}

def fhash(p):
    data = p.read_bytes()
    if p.suffix.lower() not in BINARY:
        data = data.replace(b"\r\n", b"\n").rstrip(b"\n")
    return hashlib.sha1(data).hexdigest()[:10], data.count(b"\n") + 1

files = sorted((p for p in REPO.rglob("*") if wanted(p)), key=lambda p: p.relative_to(REPO).as_posix())
folders = [f.strip("/\\").replace("\\", "/") for f in sys.argv[1:]]
if not folders:
    groups = defaultdict(list)
    for p in files:
        groups[p.parent.relative_to(REPO).as_posix()].append(p)
    for g in sorted(groups):
        h = hashlib.sha1()
        for p in groups[g]:
            h.update(p.name.encode() + b"\0" + fhash(p)[0].encode())
        print(f"{g:55s} {len(groups[g]):4d}  {h.hexdigest()[:10]}")
    print(f"TOTAL {len(files)} files")
else:
    for p in files:
        if p.parent.relative_to(REPO).as_posix() in folders:
            d, n = fhash(p)
            print(f"{p.relative_to(REPO).as_posix():70s} {n:6d}  {d}")
```
