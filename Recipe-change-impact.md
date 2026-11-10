# Recipe: Change a File Safely

Riskiest file: [`readmenator/_config.py`](https://github.com/grisuno/ReadMenator/blob/8cd446b6ea7fe1c13379a44e0d4a512be0e783f2/readmenator/_config.py) (106 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
