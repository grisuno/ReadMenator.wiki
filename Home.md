# Second Brain

*Last synthesized: 2026-10-14 | 154 files | 7 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `_models.py`, `_config.py`, `_pipeline.py`. Architecturally it is 6 layers, dominant utility (83 files) across 7 import-based communities. Recorded risk surface: 0 security findings and 0 dependency cycles.

Surprising tissue lives between readmenator: _video, readmenator/parsers, readmenator: _diagrams: 14 extracted cross-community imports and 6 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (87% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 154 |
| Symbols | 3020 |
| Resolved imports | 606 |
| Languages | js, py |
| Communities | 7 |
| Doc coverage | 87% (134/154 files) |
| Security findings | 0 |
| Estimated read cost | ~83764 tokens (chars/4, offline so $0) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target ReadMenator
```

## Concept Wiki

- [readmenator: _video (47 files, cohesion 0.43)](community_0_readmenator_video)
- [readmenator/parsers (41 files, cohesion 0.54)](community_1_readmenator_parsers)
- [readmenator: _diagrams (24 files, cohesion 0.39)](community_2_readmenator_diagrams)
- [readmenator: _pipeline (18 files, cohesion 0.25)](community_3_readmenator_pipeline)
- [readmenator: _flowcharts (12 files, cohesion 0.44)](community_4_readmenator_flowcharts)
- [readmenator: _graphrag (9 files, cohesion 0.35)](community_5_readmenator_graphrag)
- [orphans (3 files, cohesion 0.00)](community_6_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_models.py) | 206.3 |
| [`readmenator/_config.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_config.py) | 200.1 |
| [`readmenator/_pipeline.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_pipeline.py) | 93.3 |
| [`readmenator/_app.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_app.py) | 92.7 |
| [`readmenator/parsers/__init__.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/parsers/__init__.py) | 48.2 |

## Strongest Connections

- 2 -> 0: depends_on (strength 0.9, EXTRACTED)
- 2 -> 5: depends_on (strength 0.9, EXTRACTED)
- 2 -> 4: depends_on (strength 0.9, EXTRACTED)
- 2 -> 3: depends_on (strength 0.9, EXTRACTED)
- 2 -> 1: depends_on (strength 0.9, EXTRACTED)
- 0 -> 1: depends_on (strength 0.9, EXTRACTED)
- 3 -> 0: depends_on (strength 0.9, EXTRACTED)
- 3 -> 1: depends_on (strength 0.9, EXTRACTED)
- 4 -> 0: depends_on (strength 0.9, EXTRACTED)
- 4 -> 1: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
