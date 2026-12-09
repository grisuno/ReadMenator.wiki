# Recipe: Change a File Safely

Riskiest file: [`readmenator/_config.py`](https://github.com/grisuno/ReadMenator/blob/0235e883c1ba5161488ad9eb6f095b9953bc1018/readmenator/_config.py) (114 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
