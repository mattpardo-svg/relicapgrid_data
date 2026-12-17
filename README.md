Two documentation fixes. No other changes.
1. docs/CHANGELOG.md: move the 2026-12-17 entry to the top of the entry
   list (the file is newest first), directly above the 2026-12-13 entry.
   Its text becomes only:
   "- Added `RaoInputs` (src/rao/rao_inputs.py): a frozen, format-neutral
   container for the input data; not used by the pipeline yet."
   Remove it from the bottom. No test counts, no words about runs.
2. docs/DECISIONS.md: put entry 224 under its own heading
   "## Input model" (same heading style as the other headings), and
   delete its last sentence ("The container is added only; adapter
   integration is not implemented yet.").
Then write git diff > C:\dev\gate_runs\step2_diff.txt again and show
git diff --stat.
