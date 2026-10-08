# Recipe: Reduce File Complexity

Target hotspot: [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator/_models.py)
(complexity 0.3, centrality 1.0)

1. Read dependents: `grep -n 'readmenator/_models.py' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
