Task: write one small read-only script, run it, and open its output in Notepad. Do not change, add or delete anything in the repository, do not commit, and do not open, list or read input/, output/ or logs/. Give no explanation; just confirm it ran.

1. If C:\temp does not exist, create it.
2. Create C:\temp\line_fp.py with exactly this content (keep the indentation):

import hashlib, pathlib, sys
FP = [".github/copilot-instructions.md", ".gitignore", "docs/ASSUMPTIONS.md", "docs/CHANGELOG.md", "docs/README.md", "docs/Spec_Coverage.md"]
FULL = ["README.md", "docs/libraries.csv"]
out = []
for name in FP:
    lines = pathlib.Path(name).read_bytes().decode("utf-8").replace("\r\n", "\n").rstrip("\n").split("\n")
    out.append(f"== {name} {len(lines)}")
    hashes = [hashlib.sha1(l.encode("utf-8")).hexdigest()[:4] for l in lines]
    for i in range(0, len(hashes), 20):
        out.append(f"{i + 1:4d}: " + " ".join(hashes[i:i + 20]))
for name in FULL:
    lines = pathlib.Path(name).read_bytes().decode("utf-8").replace("\r\n", "\n").rstrip("\n").split("\n")
    out.append(f"== {name} {len(lines)} FULL")
    out += [f"{i + 1:4d}| {l}" for i, l in enumerate(lines)]
pathlib.Path(r"C:\temp\docs_lines.txt").write_text("\n".join(out) + "\n", encoding="utf-8")
print("done", len(out), "lines")

3. From the repository root run:  .venv\Scripts\python.exe C:\temp\line_fp.py
4. Open the result:  notepad C:\temp\docs_lines.txt
