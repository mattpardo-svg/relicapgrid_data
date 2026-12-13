Continue the same task. Do not redo finished fixes.
1. Re-run the DC targeted tests and report the result line.
2. Report which test was deselected in the empty-refresh/AC/single-pass
   run and why. If it was deselected only to avoid a slow run or a
   restricted folder, run it now and report the result.
3. Run the post-fix mock warning check (same case and method as before)
   and show the warning table: message, count before, count after,
   handling.
4. Write the delta:
     git diff > C:\dev\gate_runs\step0_fix_diff.txt
     git diff --stat > C:\dev\gate_runs\step0_fix_stat.txt
   and show the --stat in chat.
Do not stop before item 4 is done. No commit, no push.
