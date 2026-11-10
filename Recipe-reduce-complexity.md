# Recipe: Reduce File Complexity

Target hotspot: [`readmenator/_vendor/force-graph.min.js`](https://github.com/grisuno/ReadMenator/blob/8cd446b6ea7fe1c13379a44e0d4a512be0e783f2/readmenator/_vendor/force-graph.min.js)
(complexity 0.3, centrality 1.0)

1. Read dependents: `grep -n 'readmenator/_vendor/force-graph.min.js' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
