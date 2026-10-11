# readmenator: _graphrag

*Community 4 | 22 files | cohesion 0.36*

## Definition

This community groups 22 file(s) rooted at `readmenator` with dominant language py (cohesion 0.36). Central symbols: `AgentInjector`, `Bm25Index`, `CallSite`, `Category`, `CodeboardingBuilder`, `CompositeRanker`, `ConceptExtractor`, `DocProjection`. Core file: [`tests/test_ranking.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_ranking.py) (72 symbols). Documented purpose: ReadMenator -- Zero-token polyglot codebase knowledge graph generator.  Public API: Config, Symbol, Node, Edge, EdgeKind, Morphism, Category, and readmenatorApp.

## Files

### `readmenator` (13 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`readmenator/__init__.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/__init__.py) | py | utility | 0 | yes |
| [`readmenator/_agent_injector.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py) | py | infrastructure | 14 | yes |
| [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py) | py | utility | 26 | yes |
| [`readmenator/_codeboarding.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_codeboarding.py) | py | utility | 20 | yes |
| [`readmenator/_concepts.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_concepts.py) | py | utility | 8 | yes |
| [`readmenator/_explain.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_explain.py) | py | utility | 3 | yes |
| [`readmenator/_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_graphrag.py) | py | utility | 53 | yes |
| [`readmenator/_ollama.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_ollama.py) | py | utility | 7 | yes |
| [`readmenator/_projections.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_projections.py) | py | utility | 15 | yes |
| [`readmenator/_query.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_query.py) | py | data_access | 17 | yes |
| [`readmenator/_rank.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_rank.py) | py | utility | 18 | yes |

### `tests` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_agent_injector.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_agent_injector.py) | py | testing | 38 | yes |
| [`tests/test_agent_output.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_agent_output.py) | py | testing | 45 | no |
| [`tests/test_concepts.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_concepts.py) | py | testing | 8 | no |
| [`tests/test_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_graphrag.py) | py | testing | 28 | yes |
| [`tests/test_ollama.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_ollama.py) | py | testing | 4 | yes |
| [`tests/test_query.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_query.py) | py | testing | 18 | no |
| [`tests/test_ranking.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_ranking.py) | py | testing | 72 | yes |
| [`tests/test_readme_injector.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_readme_injector.py) | py | testing | 26 | yes |
| [`tests/test_symindex.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_symindex.py) | py | testing | 10 | yes |

*... and 2 more files in this community.*


## Key Symbols

- `ensure_readmenator_installed` (function, [`readmenator/_agent_injector.py:107`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L107)) `def ensure_readmenator_installed()` - Check if readmenator is installed via pip; install it if missing.
- `AgentInjector` (class, [`readmenator/_agent_injector.py:129`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L129)) `class AgentInjector` - Injects a link to KNOWLEDGE_BASE.md into AI agent instruction files.
- `__init__` (method, [`readmenator/_agent_injector.py:140`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L140)) `def __init__(self, kb_filename, agent_output_dir, agent_files, agent_globs, wiki`
- `inject` (method, [`readmenator/_agent_injector.py:154`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L154)) `def inject(self, project_root)` - Inject KB reference into all discovered agent files.
- `remove` (method, [`readmenator/_agent_injector.py:172`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L172)) `def remove(self, project_root)` - Remove KB injection from all discovered agent files.
- `find_agent_files` (method, [`readmenator/_agent_injector.py:185`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L185)) `def find_agent_files(self, project_root)` - Public accessor: return all detected agent files.
- `_find_agent_files` (method, [`readmenator/_agent_injector.py:189`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L189)) `def _find_agent_files(self, root)`
- `_inject_single` (method, [`readmenator/_agent_injector.py:203`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L203)) `def _inject_single(self, path)`
- `_extract_current_injection` (method, [`readmenator/_agent_injector.py:241`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L241)) `def _extract_current_injection(content)`
- `_remove_old_injection` (method, [`readmenator/_agent_injector.py:250`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L250)) `def _remove_old_injection(content)`
- `_remove_single` (method, [`readmenator/_agent_injector.py:260`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L260)) `def _remove_single(self, path)`
- `_build_injection` (method, [`readmenator/_agent_injector.py:276`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L276)) `def _build_injection(self, fmt)`
- `_build_mdc_injection` (method, [`readmenator/_agent_injector.py:288`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L288)) `def _build_mdc_injection(self)` - Build Cursor .mdc injection body (frontmatter added separately).
- `_prepend_mdc_frontmatter` (method, [`readmenator/_agent_injector.py:293`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py#L293)) `def _prepend_mdc_frontmatter(content, injection)` - Prepend Cursor frontmatter so the rule is auto-attached.
- `EdgeKind` (class, [`readmenator/_category.py:24`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L24)) `class EdgeKind(str, Enum)` - Semantic type of a morphism between two code artifacts.
- `__str__` (method, [`readmenator/_category.py:38`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L38)) `def __str__(self)`
- `Morphism` (class, [`readmenator/_category.py:57`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L57)) `class Morphism` - A typed directed edge between two code artifacts.
- `weight` (method, [`readmenator/_category.py:73`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L73)) `def weight(self)` - Effective weight for ranking = semantic weight * confidence.
- `Category` (class, [`readmenator/_category.py:78`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L78)) `class Category` - A category of code artifacts with typed morphisms.
- `__init__` (method, [`readmenator/_category.py:86`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L86)) `def __init__(self)`
- `add_object` (method, [`readmenator/_category.py:92`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L92)) `def add_object(self, obj_id)`
- `add_morphism` (method, [`readmenator/_category.py:95`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L95)) `def add_morphism(self, m)`
- `objects` (method, [`readmenator/_category.py:103`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L103)) `def objects(self)`
- `morphisms` (method, [`readmenator/_category.py:107`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L107)) `def morphisms(self)`
- `outgoing` (method, [`readmenator/_category.py:110`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L110)) `def outgoing(self, obj_id)`
- `incoming` (method, [`readmenator/_category.py:113`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L113)) `def incoming(self, obj_id)`
- `compose` (method, [`readmenator/_category.py:116`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L116)) `def compose(self, a, b)` - Compose two morphisms if target of a matches source of b.
- `paths` (method, [`readmenator/_category.py:133`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L133)) `def paths(self, source, target, max_depth)` - Find all composition paths from source to target up to max_depth.
- `dfs` (method, [`readmenator/_category.py:139`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L139)) `def dfs(current, goal, path, depth)`
- `_compose_kind` (method, [`readmenator/_category.py:157`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py#L157)) `def _compose_kind(a, b)` - Determine the composite edge kind.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 34
- Cross-boundary resolved imports (EXTRACTED): 57

## Connections

- [EXTRACTED] depends_on community 4 <-> 3 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_app.py.
- [EXTRACTED] depends_on community 4 <-> 0 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_config.py.
- [EXTRACTED] depends_on community 4 <-> 1 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_models.py.
- [EXTRACTED] depends_on community 4 <-> 2 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_uml.py.
- [INFERRED] bridges community 3 <-> 4 (strength 0.5): Inferred cross-community bridge: readmenator.py reaches tests/test_agent_injector.py in 5 hops.
- [INFERRED] bridges community 3 <-> 4 (strength 0.5): Inferred cross-community bridge: readmenator.py reaches tests/test_readme_injector.py in 5 hops.
- [INFERRED] bridges community 4 <-> 2 (strength 0.5): Inferred cross-community bridge: tests/test_agent_injector.py reaches tests/test_graphlayout.py in 5 hops.
- [INFERRED] bridges community 4 <-> 0 (strength 0.5): Inferred cross-community bridge: tests/test_agent_injector.py reaches tests/test_resolver.py in 5 hops.
- [INFERRED] shares_context community 4 <-> 5 (strength 0.5): Inferred shared context (language py and layer utility) with no import path between community 4 (readmenator: _graphrag) and community 5 (orphans).

## Risks

- [taint high] [`readmenator/_agent_injector.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py) -> [`readmenator/_agent_injector.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py) via `subprocess` (0 hops)
- [taint high] [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_diagrams.py) -> [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py) via `subprocess` (2 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_documentation.py) -> [`readmenator/_rank.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_rank.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_documentation.py) -> [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py) via `subprocess` (2 hops)

## Open Questions

- Why do 3 file(s) lack file-level docs (e.g. [`tests/test_agent_output.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_agent_output.py))? What purpose do they serve?
- Is the dangerous import `subprocess` in [`readmenator/_agent_injector.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py) still required, or can it be isolated?
- What would break if the most connected file in readmenator: _graphrag changed?
- Should readmenator: _graphrag be split, given cohesion 0.36?

## Sources

- [`readmenator/__init__.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/__init__.py)
- [`readmenator/_agent_injector.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_agent_injector.py)
- [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py)
- [`readmenator/_codeboarding.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_codeboarding.py)
- [`readmenator/_concepts.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_concepts.py)
- [`readmenator/_explain.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_explain.py)
- [`readmenator/_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_graphrag.py)
- [`readmenator/_ollama.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_ollama.py)
- [`readmenator/_projections.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_projections.py)
- [`readmenator/_query.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_query.py)
- [`readmenator/_rank.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_rank.py)
- [`readmenator/_readme_injector.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_readme_injector.py)
- [`readmenator/_symindex.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_symindex.py)
- [`tests/test_agent_injector.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_agent_injector.py)
- [`tests/test_agent_output.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_agent_output.py)
- [`tests/test_concepts.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_concepts.py)
- [`tests/test_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_graphrag.py)
- [`tests/test_ollama.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_ollama.py)
- [`tests/test_query.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_query.py)
- [`tests/test_ranking.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_ranking.py)
- *... and 2 more*
