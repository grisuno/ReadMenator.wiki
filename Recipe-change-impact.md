# Recipe: Change a File Safely

Riskiest file: [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/15acb8294e7e85fe26af3c2ea01d88dd06387e47/readmenator/_category.py) (92 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
