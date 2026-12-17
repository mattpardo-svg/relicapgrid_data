Yes. Use one short Python command: read docs/CHANGELOG.md as bytes,
remove all trailing CR/LF bytes, then append exactly one line ending of
the same kind the file uses (CRLF if the file contains b"\r\n", else LF),
and write it back. Change nothing else. Then run git diff --check (must
print nothing) and show git diff --stat.
