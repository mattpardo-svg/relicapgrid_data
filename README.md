import hashlib
import sys
from collections import defaultdict
from pathlib import Path

REPO = Path.cwd()
SKIP_TOP = {".git", ".venv", "venv", "input", "output", "logs", "tmp", "use_cases"}
SKIP_ANY = {"__pycache__", ".pytest_cache", ".tmp", ".mypy_cache", ".ruff_cache", ".idea", ".vscode"}
BINARY = {".zip", ".png", ".jpg", ".jpeg", ".gif", ".ico", ".pdf", ".xlsx", ".docx", ".pkl", ".parquet"}


def wanted(path):
    parts = path.relative_to(REPO).parts
    if parts[0] in SKIP_TOP or set(parts) & SKIP_ANY:
        return False
    if any(p.startswith("_") and p.endswith("_gate") for p in parts):
        return False
    return path.is_file() and path.suffix not in {".pyc", ".pyo"}


def file_hash(path):
    data = path.read_bytes()
    lines = 0
    if path.suffix.lower() not in BINARY:
        data = data.replace(b"\r\n", b"\n").rstrip(b"\n")
        lines = data.count(b"\n") + 1 if data else 0
    return hashlib.sha1(data).hexdigest()[:10], lines


def all_files():
    return sorted((p for p in REPO.rglob("*") if wanted(p)), key=lambda p: p.relative_to(REPO).as_posix())


def main(folders):
    files = all_files()
    if not folders:
        by_folder = defaultdict(list)
        for path in files:
            by_folder[path.parent.relative_to(REPO).as_posix() or "."].append(path)
        for folder in sorted(by_folder):
            digest = hashlib.sha1()
            for path in by_folder[folder]:
                digest.update(path.name.encode() + b"\0" + file_hash(path)[0].encode())
            print(f"{folder:55s} {len(by_folder[folder]):4d}  {digest.hexdigest()[:10]}")
        print(f"TOTAL {len(files)} files")
        return
    roots = [f.strip("/\\").replace("\\", "/") for f in folders]
    for path in files:
        relative = path.relative_to(REPO).as_posix()
        parent = path.parent.relative_to(REPO).as_posix() or "."
        if parent in roots:
            digest, lines = file_hash(path)
            print(f"{relative:70s} {lines:6d}  {digest}")


if __name__ == "__main__":
    if not (REPO / "src").is_dir():
        sys.exit("Run this from the repository root (src not found).")
    main(sys.argv[1:])
