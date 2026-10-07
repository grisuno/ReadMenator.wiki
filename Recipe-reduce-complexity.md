# Recipe: Reduce File Complexity

Target hotspot: [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/b8b4c8df21ea5a8c9c9199482744d8d305c2a4b9/readmenator/_models.py)
(complexity 0.2, centrality 1.0)

1. Read dependents: `grep -n 'readmenator/_models.py' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
