TASK: create one temporary script outside the repository, run it once,
delete it. The golden gate may be running at the same time: do not change,
stage or commit anything in the repository, and do not run any tests.

1. Save the code below exactly as it is as C:\dev\make_patch.py (UTF-8).
2. From C:\dev\rao_prototype_gitlab run:
   .venv\Scripts\python.exe C:\dev\make_patch.py C:\dev\rao_prototype_gitlab 9a35f36 C:\dev\step6a_patch.txt
3. Show the full output. It must end with failed=0. If there is an error
   or a FAIL line, show it, change nothing and stop.
4. Delete C:\dev\make_patch.py. Keep C:\dev\step6a_patch.txt.
5. Run git status --short and confirm that nothing in the repository
   changed because of this.

```python
"""Write a compact, self-checked patch: python make_patch.py REPO BASE OUTFILE

Compares the commit BASE with the current working files.
"""
import difflib, hashlib, json, re, subprocess, sys
from collections import Counter
from pathlib import Path

TOKEN = re.compile(r"[A-Za-z_]\w*(?:\.\w+)*")


def sha(lines, n):
    return hashlib.sha1("\n".join(lines).encode("utf-8")).hexdigest()[:n]


def swap(line, table):
    return TOKEN.sub(lambda m: table.get(m.group(), m.group()), line)


def encode(line):
    body = line.lstrip(" ")
    count, text = len(line) - len(body), body.rstrip(" ")
    tail = len(body) - len(text)
    return f"{count}|" + text.replace("\t", "<TAB>") + (f"<TS:{tail}>" if tail else "")


def decode(line):
    count, body = line.split("|", 1)
    m = re.search(r"<TS:(\d+)>$", body)
    tail = int(m.group(1)) if m else 0
    body = body[:m.start()] if m else body
    return " " * int(count) + body.replace("<TAB>", "\t") + " " * tail


def token_changes(old, new):
    """Token replacements that turn old into new, or None."""
    a, b = TOKEN.findall(old), TOKEN.findall(new)
    if len(a) != len(b) or TOKEN.sub("\0", old) != TOKEN.sub("\0", new):
        return None
    table = {}
    for x, y in zip(a, b):
        if table.setdefault(x, y) != y:
            return None
    return {x: y for x, y in table.items() if x != y}


def rebuild(olds, own, ops, rules):
    out = []
    for op in ops:
        m = re.match(r"K (?:(\d+):)?(\d+)\.\.(\d+)(?: ([\d,]+))?$", op)
        if m:
            source = olds[int(m.group(1))] if m.group(1) else own
            table = dict(rules[int(i)] for i in m.group(4).split(",")) if m.group(4) else {}
            out += [swap(line, table) for line in source[int(m.group(2)) - 1:int(m.group(3))]]
        elif not op.startswith("T "):
            out.append(decode(op))
    return out


def main():
    repo, base, outfile = sys.argv[1:4]

    def git(*args):
        return subprocess.run(["git", "-C", repo, *args], check=True, capture_output=True).stdout.decode("utf-8")

    def split(text):
        return text.replace("\r\n", "\n").rstrip("\n").split("\n")

    changes = {}
    for row in git("diff", "--name-status", "--no-renames", base).splitlines():
        status, path = row.split("\t")
        changes[path] = status
    for path in git("ls-files", "--others", "--exclude-standard").splitlines():
        if not path.startswith(".vscode/"):
            changes[path] = "A"
    files = []
    for path, status in sorted(changes.items()):
        old = [] if status == "A" else split(git("show", f"{base}:{path}"))
        new = [] if status == "D" else split((Path(repo) / path).read_bytes().decode("utf-8"))
        files.append((path, status, old, new))

    # Collect the renames.
    seen = Counter()
    for _, status, old, new in files:
        if status != "M":
            continue
        for tag, a, b, c, d in difflib.SequenceMatcher(None, old, new, autojunk=False).get_opcodes():
            if tag != "replace":
                continue
            for x in old[a:b]:
                for y in new[c:d]:
                    change = token_changes(x, y)
                    if change and len(change) <= 3 and len(TOKEN.findall(x)) > len(change):
                        seen.update(change.items())
                        break
    for x, y in list(seen):
        short = (x.rpartition(".")[2], y.rpartition(".")[2])
        if "." in x and short[0] != short[1]:
            seen[short] += 1
    rename, order = {}, [pair for pair, _ in seen.most_common()]
    for x, y in order:
        rename.setdefault(x, y)

    def same(line):
        return swap(line, rename)

    pool = {}
    for number, (_, _, old, _) in enumerate(files, 1):
        for i, line in enumerate(old):
            if line.strip():
                pool.setdefault(same(line), []).append((number, i))
    used = {}

    def rule_id(pair):
        return used.setdefault(pair, len(used) + 1)

    def extend(source, i, new, j, limit):
        """Longest run source[i:] -> new[j:] with one rename table."""
        table, n, kept = {}, 0, set()
        while n < limit and i + n < len(source):
            old, want = source[i + n], new[j + n]
            change = {} if old == want else token_changes(old, want)
            if change is None or any(pair not in seen for pair in change.items()):
                break
            tokens = set(TOKEN.findall(old))
            stay = tokens - set(change)
            if any(table.get(x, y) != y for x, y in change.items()) or stay & set(table) or kept & set(change):
                break
            table.update(change)
            kept |= stay
            n += 1
        return n, table

    body, literal_total, block_total = [], 0, 0
    for number, (path, status, old, new) in enumerate(files, 1):
        ops, pending = [], []

        def flush():
            nonlocal literal_total, block_total
            for k in range(0, len(pending), 40):
                part = pending[k:k + 40]
                ops.append("T " + sha(part, 8))
                ops.extend(encode(line) for line in part)
                literal_total += len(part)
                block_total += 1
            pending.clear()

        def keep(prefix, i, n, table):
            flush()
            ids = ",".join(str(k) for k in sorted(rule_id(p) for p in table.items()))
            ops.append(f"K {prefix}{i + 1}..{i + n}" + (f" {ids}" if ids else ""))

        if status != "D":
            align = {}
            left, right = [same(x) for x in old], [same(x) for x in new]
            for a, b, n in difflib.SequenceMatcher(None, left, right, autojunk=False).get_matching_blocks():
                align.update({b + k: a + k for k in range(n)})
            j = 0
            while j < len(new):
                if j in align:
                    n, table = extend(old, align[j], new, j, len(new) - j)
                    if n:
                        keep("", align[j], n, table)
                        j += n
                        continue
                stop = next((k for k in range(j, len(new)) if k in align), len(new))
                best = (0, None, None, None)
                for source, i in pool.get(same(new[j]), [])[:50]:
                    n, table = extend(files[source - 1][2], i, new, j, stop - j)
                    if n > best[0]:
                        best = (n, source, i, table)
                if best[0] >= 3:
                    keep(f"{best[1]}:", best[2], best[0], best[3])
                    j += best[0]
                else:
                    pending.append(new[j])
                    j += 1
            flush()
        info = {"n": number, "path": path, "status": status, "OLD": sha(old, 10) if old else "-",
                "NEW": sha(new, 10) if new else "-", "OPS": sha([o for o in ops if o[:2] in ("K ", "T ")], 8)}
        body.append((info, ops, old, new))

    pairs = list(used)
    text = []
    for k in range(0, len(pairs), 30):
        rows = [f"{k + n + 1} {x} {y}" for n, (x, y) in enumerate(pairs[k:k + 30])]
        text += ["W " + sha(rows, 8), *rows]
    olds = {info["n"]: old for info, _, old, _ in body}
    rules = {n: pair for n, pair in enumerate(pairs, 1)}
    failed = 0
    for info, ops, old, new in body:
        text += ["FILE " + json.dumps(info), *ops]
        if info["status"] != "D":
            ok = rebuild(olds, old, ops, rules) == new
            failed += not ok
            if not ok:
                print("FAIL", info["path"])
    text += ["END", f"TOTAL files={len(files)} rules={len(pairs)} literal_lines={literal_total} blocks={block_total}"]
    with open(outfile, "w", encoding="utf-8", newline="\n") as stream:
        stream.write("\n".join(text) + "\n")
    print(f"{text[-1]} patch_lines={len(text)} failed={failed}")


if __name__ == "__main__":
    main()
```
