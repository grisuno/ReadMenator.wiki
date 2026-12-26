# Recipe: Change a File Safely

Riskiest file: [`readmenator/_config.py`](https://github.com/grisuno/ReadMenator/blob/bd6c32ee43e3bcfb382fd2f4ec4295baa81ab662/readmenator/_config.py) (117 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
