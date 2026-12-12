Decision on item J: keep the current behaviour. A missing key raising
ConfigKeyError is intentional (Decision 19). Make no change for J; report
it as "kept, intentional".

Decision on item H, stop-reason field: before changing anything for H,
report the discrepancy you found (which document says what, and what the
current output schema has). Then use this rule:
- Record "nx_refresh_empty" in the same in-memory field where the loop
  already records its other stop or revert reasons.
- Write it to output files only where those other reasons are written
  today. Do not add new columns or new output files.
- If the other reasons are written to the log only, write this one to the
  log only.
Do not change the document that is out of date; only report it.

Item H3 (dc) stays unchanged, as stated in the task.

Now continue the task: finish the STEP 2 status check for A-C and E-G,
update C:\dev\gate_runs\step0_status.txt, then do STEP 3 to STEP 6 for all
items that are PARTLY or OPEN (except J). All rules R1-R10 still apply.
