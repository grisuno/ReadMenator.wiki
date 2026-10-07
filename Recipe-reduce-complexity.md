# Recipe: Reduce File Complexity

Target hotspot: [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/891042bb38ca3724ff11f8ad5b798a71245907c7/readmenator/_models.py)
(complexity 0.2, centrality 1.0)

1. Read dependents: `grep -n 'readmenator/_models.py' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
