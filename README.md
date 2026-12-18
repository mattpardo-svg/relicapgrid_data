One change in docs/CHANGELOG.md, nothing else. Replace the second bullet
of the 2026-12-18 entry (the line starting "- Added boundary,
fixture-equivalence") with exactly:

- Tests: port boundary, adapter equivalence with direct parser calls, object identity, and read and log order (17 new).

Then run git diff --check (must print nothing) and stop.
