Plan approved, including optional additions 1-3. Implement phase 2.

Additional requirements:
- Keep all known-exception data in one clearly marked section at the top
  of tests/test_rao_architecture.py, one dictionary per rule, entries
  sorted, each with its one-line reason.
- The module must run in seconds: static parsing only, no import of
  application modules, no network or file loading beyond reading src/.
- Do not change any existing test, even where your new check is stricter
  (for example the port-import check). Overlaps are handled in a later
  test audit.

Order of work:
1. Write the synthetic scanner tests first; run them and show they fail
   for the expected reason.
2. Implement the helpers and the repository checks.
3. Run only tests/test_rao_architecture.py and show the result and its
   run time. Do not run the full suite or the golden gate.
4. docs/DECISIONS.md: decision 228 under "Input model" (new entry only):
   the architecture rules, the ratchet in both directions, and that the
   exception lists only shrink. docs/CHANGELOG.md: one short entry at the
   top with one "Tests:" line giving the number of collected cases. No run
   status.
5. git diff --check must print nothing.

Do not commit. When done, write in chat: fail-first evidence; the test
result and run time; the number of collected cases; the number of entries
per exception list; git diff --stat; any deviation from the plan, with the
reason. Then stop.
