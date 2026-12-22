Preserve the exact current behaviour, including partially populated maps
after an exception. The phrase "empty-map fallback" in the task was
inaccurate: the requirement is that the moved code behaves exactly like
today's code on every path (same initial empty maps, same incremental
population, same exception logging, no clearing). Move the block as it
is; do not add or change any error handling.

Add to the planned tests: an equivalence test where the source raises
part-way through, showing the adapter returns the same partial maps and
logs the same records as today's code.

Continue phase 1 and write the full plan (items 1-9), then stop. Do not
change any file yet.
