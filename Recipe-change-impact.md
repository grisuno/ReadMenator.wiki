# Recipe: Change a File Safely

Riskiest file: [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/65fbc51762e75abac8124beb2aa88a85f08c3c40/readmenator/_category.py) (104 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
