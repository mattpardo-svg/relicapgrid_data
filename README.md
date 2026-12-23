Select-String -Path C:\dev\gate_runs\step6a\gate_step6a.txt, C:\dev\gate_runs\step6a2\gate_step6a2.txt -Pattern "'cells'", " passed", "GATE PASSED" | Select-Object Filename, Line | Format-List
