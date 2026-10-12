# Recipe: Reduce File Complexity

Target hotspot: [`readmenator/_vendor/force-graph.min.js`](https://github.com/grisuno/ReadMenator/blob/fcc85bf64db79e065f7aed704e7abce2e88b2671/readmenator/_vendor/force-graph.min.js)
(complexity 0.4, centrality 1.0)

1. Read dependents: `grep -n 'readmenator/_vendor/force-graph.min.js' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
