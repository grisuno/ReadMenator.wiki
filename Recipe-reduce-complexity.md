# Recipe: Reduce File Complexity

Target hotspot: [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/46172b2503a6bc239d00000f59bed56eccd6a491/readmenator/_models.py)
(complexity 0.2, centrality 1.0)

1. Read dependents: `grep -n 'readmenator/_models.py' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
