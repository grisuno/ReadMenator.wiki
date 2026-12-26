# Recipe: Change a File Safely

Riskiest file: [`readmenator/_config.py`](https://github.com/grisuno/ReadMenator/blob/54ef40d2506240dc4ac07dd1b271c1a5eebe804f/readmenator/_config.py) (115 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
