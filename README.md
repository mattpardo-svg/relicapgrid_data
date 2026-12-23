Select-String -Path C:\dev\gate_runs\step6a*\gate_step6a*.txt -Pattern "'cells'" | ForEach-Object Line
