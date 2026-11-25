# Recipe: Reduce File Complexity

Target hotspot: [`readmenator/_vendor/force-graph.min.js`](https://github.com/grisuno/ReadMenator/blob/43b283e45ff75ea8e96d83fccb257118955b595a/readmenator/_vendor/force-graph.min.js)
(complexity 0.3, centrality 1.0)

1. Read dependents: `grep -n 'readmenator/_vendor/force-graph.min.js' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
