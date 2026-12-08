Task: compare file hashes. Change nothing in the repository. Do not commit. Do not open input/, output/ or logs/.

1. Save the text between the two lines below exactly as $env:TEMP\local_hash.txt (not in the repository).
----- START -----
PASTE HERE
----- END -----
2. In C:\dev\rao_prototype_gitlab, run:
.venv\Scripts\python.exe $env:TEMP\rao_tree_hash.py . .github agent-hooks .github/agent-hooks docs public_data src src/.streamlit src/rao/config src/rao/pre_milp src/rao_pages tests tests/tools tests/tools/golden tools > $env:TEMP\vm_hash.txt
3. Run:
Compare-Object (gc $env:TEMP\local_hash.txt) (gc $env:TEMP\vm_hash.txt) | % { "$($_.SideIndicator) $($_.InputObject)" }
4. Show me the full output of step 3 as plain text. Do not explain it.
