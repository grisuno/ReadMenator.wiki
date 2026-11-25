# readmenator: _mcp_server

*Community 4 | 15 files | cohesion 0.32*

## Definition

This community groups 15 file(s) rooted at `readmenator` with dominant language py (cohesion 0.32). Central symbols: `Bm25Index`, `Category`, `CompositeRanker`, `DocProjection`, `EdgeKind`, `GraphRagBuilder`, `GraphRagIndex`, `GraphRagSearcher`. Core file: [`tests/test_ranking.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/tests/test_ranking.py) (72 symbols). Documented purpose: Launcher shim that runs the readmenator CLI from a source checkout..

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`readmenator.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator.py) | py | utility | 0 | yes |
| [`readmenator/__init__.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/__init__.py) | py | utility | 0 | yes |
| [`readmenator/__main__.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/__main__.py) | py | utility | 3 | yes |
| [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py) | py | utility | 26 | yes |
| [`readmenator/_explain.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_explain.py) | py | utility | 3 | yes |
| [`readmenator/_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_graphrag.py) | py | utility | 53 | yes |
| [`readmenator/_mcp_server.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_mcp_server.py) | py | utility | 65 | yes |
| [`readmenator/_projections.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_projections.py) | py | utility | 15 | yes |
| [`readmenator/_query.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_query.py) | py | data_access | 17 | yes |
| [`readmenator/_rank.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_rank.py) | py | utility | 18 | yes |
| [`readmenator/_uml.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_uml.py) | py | utility | 25 | yes |
| [`tests/test_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/tests/test_graphrag.py) | py | testing | 28 | yes |
| [`tests/test_query.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/tests/test_query.py) | py | testing | 18 | no |
| [`tests/test_ranking.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/tests/test_ranking.py) | py | testing | 72 | yes |
| [`tests/test_uml.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/tests/test_uml.py) | py | testing | 49 | yes |

## Key Symbols

- `build_parser` (function, [`readmenator/__main__.py:18`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/__main__.py#L18)) `def build_parser()`
- `_run_tests` (function, [`readmenator/__main__.py:140`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/__main__.py#L140)) `def _run_tests()`
- `main` (function, [`readmenator/__main__.py:155`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/__main__.py#L155)) `def main()`
- `EdgeKind` (class, [`readmenator/_category.py:24`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L24)) `class EdgeKind(str, Enum)` - Semantic type of a morphism between two code artifacts.
- `__str__` (method, [`readmenator/_category.py:38`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L38)) `def __str__(self)`
- `Morphism` (class, [`readmenator/_category.py:57`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L57)) `class Morphism` - A typed directed edge between two code artifacts.
- `weight` (method, [`readmenator/_category.py:73`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L73)) `def weight(self)` - Effective weight for ranking = semantic weight * confidence.
- `Category` (class, [`readmenator/_category.py:78`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L78)) `class Category` - A category of code artifacts with typed morphisms.
- `__init__` (method, [`readmenator/_category.py:86`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L86)) `def __init__(self)`
- `add_object` (method, [`readmenator/_category.py:92`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L92)) `def add_object(self, obj_id)`
- `add_morphism` (method, [`readmenator/_category.py:95`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L95)) `def add_morphism(self, m)`
- `objects` (method, [`readmenator/_category.py:103`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L103)) `def objects(self)`
- `morphisms` (method, [`readmenator/_category.py:107`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L107)) `def morphisms(self)`
- `outgoing` (method, [`readmenator/_category.py:110`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L110)) `def outgoing(self, obj_id)`
- `incoming` (method, [`readmenator/_category.py:113`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L113)) `def incoming(self, obj_id)`
- `compose` (method, [`readmenator/_category.py:116`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L116)) `def compose(self, a, b)` - Compose two morphisms if target of a matches source of b.
- `paths` (method, [`readmenator/_category.py:133`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L133)) `def paths(self, source, target, max_depth)` - Find all composition paths from source to target up to max_depth.
- `dfs` (function, [`readmenator/_category.py:139`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L139)) `def dfs(current, goal, path, depth)`
- `_compose_kind` (method, [`readmenator/_category.py:157`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L157)) `def _compose_kind(a, b)` - Determine the composite edge kind.
- `TypedGraph` (class, [`readmenator/_category.py:181`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L181)) `class TypedGraph` - Weighted directed graph for PageRank computations.
- `__init__` (method, [`readmenator/_category.py:188`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L188)) `def __init__(self, category)`
- `_compute_out_weights` (method, [`readmenator/_category.py:197`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L197)) `def _compute_out_weights(self)`
- `nodes` (method, [`readmenator/_category.py:203`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L203)) `def nodes(self)`
- `size` (method, [`readmenator/_category.py:207`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L207)) `def size(self)`
- `node_index` (method, [`readmenator/_category.py:210`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L210)) `def node_index(self, node_id)`
- `transition_weight` (method, [`readmenator/_category.py:213`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L213)) `def transition_weight(self, source, target)` - Sum of weights of all morphisms from source to target.
- `stochastic_row` (method, [`readmenator/_category.py:221`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L221)) `def stochastic_row(self, source)` - Return dict of target -> probability for the row of *source*.
- `build_category_from_edges` (function, [`readmenator/_category.py:236`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L236)) `def build_category_from_edges(edges, resolved_edges, node_ids)` - Build a Category from lists of Edge objects.
- `_infer_edge_kind` (function, [`readmenator/_category.py:278`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py#L278)) `def _infer_edge_kind(relation)` - Map a relation string to an EdgeKind.
- `explain_rank` (function, [`readmenator/_explain.py:16`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_explain.py#L16)) `def explain_rank(node_id, ranked, category)` - Return a detailed breakdown of why *node_id* has its rank.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 22
- Cross-boundary resolved imports (EXTRACTED): 47

## Connections

- [EXTRACTED] depends_on community 4 <-> 0 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_app.py.
- [EXTRACTED] depends_on community 4 <-> 3 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_project_config.py.
- [EXTRACTED] depends_on community 4 <-> 2 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_components.py.
- [EXTRACTED] depends_on community 4 <-> 5 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_symindex.py.
- [EXTRACTED] depends_on community 4 <-> 1 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_models.py.
- [EXTRACTED] depends_on community 4 <-> 6 (strength 0.9): Extracted import edge crosses communities: readmenator/_graphrag.py imports readmenator/_resolver.py.

## Risks

- [taint high] [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_diagrams.py) -> [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py) via `subprocess` (2 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_documentation.py) -> [`readmenator/_uml.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_uml.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_documentation.py) -> [`readmenator/_rank.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_rank.py) via `subprocess` (1 hops)

## Open Questions

- Why do 1 file(s) lack file-level docs (e.g. [`tests/test_query.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/tests/test_query.py))? What purpose do they serve?
- What would break if the most connected file in readmenator: _mcp_server changed?
- Should readmenator: _mcp_server be split, given cohesion 0.32?

## Sources

- [`readmenator.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator.py)
- [`readmenator/__init__.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/__init__.py)
- [`readmenator/__main__.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/__main__.py)
- [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_category.py)
- [`readmenator/_explain.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_explain.py)
- [`readmenator/_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_graphrag.py)
- [`readmenator/_mcp_server.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_mcp_server.py)
- [`readmenator/_projections.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_projections.py)
- [`readmenator/_query.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_query.py)
- [`readmenator/_rank.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_rank.py)
- [`readmenator/_uml.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/readmenator/_uml.py)
- [`tests/test_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/tests/test_graphrag.py)
- [`tests/test_query.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/tests/test_query.py)
- [`tests/test_ranking.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/tests/test_ranking.py)
- [`tests/test_uml.py`](https://github.com/grisuno/ReadMenator/blob/e90663a9ff7889bf7b9eb185a8e359b817269b47/tests/test_uml.py)
