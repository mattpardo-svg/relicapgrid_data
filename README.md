Two small documentation fixes, nothing else:
1. Restore the original three-space indentation at
   docs/specs/nx_cra_specs.md:1866 and docs/specs/rd_pra_specs.md:134.
   Only the helper name may differ from HEAD on these lines.
2. Show the full text of decision 229 and of the new CHANGELOG entry as
   normal wrapped text, not in a code block. They were cut off on the
   right.
Then show git diff --stat for docs/ and stop. Do not commit.
