Continue the previous task. Same rules as before.

A. Report the full relative path of each of these tracked files (path only,
   do not open them): libraries.csv, CGM_package_hvdc.zip,
   NCP_mock_all_ras.zip, NCP_mock_hvdc.zip
   Use: git ls-files | Select-String "libraries.csv|CGM_package_hvdc.zip|NCP_mock_all_ras.zip|NCP_mock_hvdc.zip"

B. Step 19, the test suite, takes about 25 minutes. Do NOT start it again
   if it is still running.
   1. Check whether a python process is running pytest:
      Get-CimInstance Win32_Process -Filter "Name='python.exe'" | Select-Object ProcessId, CommandLine
   2. If pytest is running: wait. Every 3 minutes, check the last 3 lines
      of C:\dev\gate_runs\pytest_baseline.txt and whether the process still
      exists. Repeat until the process has ended. Do not stop early, do not
      report "incomplete" while it is running.
   3. If no pytest is running and the log has no final summary line, start
      it once:
      .venv\Scripts\python.exe -m pytest -q > C:\dev\gate_runs\pytest_baseline.txt 2>&1
      and wait the same way.
   4. Report the final summary line of the log.

C. Then step 20 (gate), with the same waiting method, into
   C:\dev\gate_runs\gate_baseline.txt. Report the exit code and every gate
   stage with its pass/fail result.

D. Step 21: git status --porcelain (expected empty).

E. Do NOT create the tag yet. Report A-D and stop.
