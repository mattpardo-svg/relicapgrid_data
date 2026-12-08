Task: run one command from the repository root, then open the file it writes in Notepad. Change nothing in the repository, do not commit, do not open input/, output/ or logs/. No explanation.

.venv\Scripts\python.exe -c "a=open('src/rao/config/rao_config.default.yaml','rb').read().decode().replace(chr(13),'').split(chr(10));b=open('src/rao/config/rao_config.yaml','rb').read().decode().replace(chr(13),'').split(chr(10));o=[f'lines default {len(a)} active {len(b)}']+[f'{i+1}: {x!r} -> {y!r}' for i,(x,y) in enumerate(zip(a,b)) if x!=y]+[f'extra active {i+1}: {y!r}' for i,y in enumerate(b[len(a):],len(a))];open(r'C:\temp\rao_config_diff.txt','w').write(chr(10).join(o))"

notepad C:\temp\rao_config_diff.txt
