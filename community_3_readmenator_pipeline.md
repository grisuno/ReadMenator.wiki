# readmenator: _pipeline

*Community 3 | 18 files | cohesion 0.25*

## Definition

This community groups 18 file(s) rooted at `readmenator` with dominant language py (cohesion 0.25). Central symbols: `AnalyticsBuilder`, `AnalyzerFactory`, `CodePropertyGraph`, `ConceptExtractor`, `DeepAnalysisRunner`, `DocumentationGenerator`, `Embedder`, `ExclusionEntry`. Core file: [`tests/test_interactive_graph.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_interactive_graph.py) (60 symbols). Documented purpose: Corpus analytics aggregations for the readmenator knowledge graph.  Computes the explorer dashboard payloads (attribution funnel, distributions, scatter, rule y.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`readmenator/_analytics.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py) | py | utility | 9 | yes |
| [`readmenator/_concepts.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_concepts.py) | py | utility | 8 | yes |
| [`readmenator/_cpg.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_cpg.py) | py | utility | 6 | yes |
| [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) | py | utility | 31 | yes |
| [`readmenator/_embed.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_embed.py) | py | utility | 11 | yes |
| [`readmenator/_exclusions.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_exclusions.py) | py | utility | 11 | yes |
| [`readmenator/_exporter.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_exporter.py) | py | utility | 16 | yes |
| [`readmenator/_pipeline.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_pipeline.py) | py | utility | 53 | yes |
| [`readmenator/_provenance.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_provenance.py) | py | utility | 10 | yes |
| [`readmenator/_scantext.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_scantext.py) | py | utility | 4 | yes |
| [`readmenator/_uml.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_uml.py) | py | utility | 25 | yes |
| [`readmenator/_yaralite.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_yaralite.py) | py | utility | 20 | yes |
| [`tests/test_concepts.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_concepts.py) | py | testing | 8 | no |
| [`tests/test_cpg.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_cpg.py) | py | testing | 11 | no |
| [`tests/test_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_documentation.py) | py | testing | 29 | no |
| [`tests/test_exporter.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_exporter.py) | py | testing | 15 | yes |
| [`tests/test_interactive_graph.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_interactive_graph.py) | py | testing | 60 | yes |
| [`tests/test_uml.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_uml.py) | py | testing | 49 | yes |

## Key Symbols

- `AnalyticsBuilder` (class, [`readmenator/_analytics.py:25`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py#L25)) `class AnalyticsBuilder` - Builds analytics payloads from scanned topology and findings.
- `__init__` (method, [`readmenator/_analytics.py:28`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py#L28)) `def __init__(self, config)` - Initialise with application configuration.
- `build` (method, [`readmenator/_analytics.py:36`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py#L36)) `def build(self, nodes, edges, resolved_edges, analysis, findings, layers, v2, ho` - Build the full analytics payload.
- `_layer_distribution` (method, [`readmenator/_analytics.py:100`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py#L100)) `def _layer_distribution(self, nodes, layers)` - Count files per architectural layer.
- `_language_distribution` (method, [`readmenator/_analytics.py:112`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py#L112)) `def _language_distribution(self, nodes)` - Count files per programming language.
- `_hotspot_ranking` (method, [`readmenator/_analytics.py:120`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py#L120)) `def _hotspot_ranking(self, nodes, fan_in, fan_out, hotspots)` - Rank files by combined symbol and connectivity weight.
- `_rule_yield` (method, [`readmenator/_analytics.py:152`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py#L152)) `def _rule_yield(self, findings)` - Count security findings per rule with severity breakdown.
- `_size_bands` (method, [`readmenator/_analytics.py:164`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py#L164)) `def _size_bands(self, nodes)` - Bucket files by symbol-count bands.
- `_scatter` (method, [`readmenator/_analytics.py:181`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py#L181)) `def _scatter(self, nodes, fan_in, fan_out, layers)` - Build a file scatter of symbols versus connectivity.
- `verb_for_relation` (function, [`readmenator/_concepts.py:33`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_concepts.py#L33)) `def verb_for_relation(relation)` - Return the verb label for a structural edge relation.
- `ConceptExtractor` (class, [`readmenator/_concepts.py:38`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_concepts.py#L38)) `class ConceptExtractor` - Builds a ConceptGraph from scanned nodes and structural edges.
- `__init__` (method, [`readmenator/_concepts.py:41`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_concepts.py#L41)) `def __init__(self, config)` - Store configuration for concept extraction budgets.
- `extract` (method, [`readmenator/_concepts.py:47`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_concepts.py#L47)) `def extract(self, nodes, edges, resolved_edges)` - Build concepts and verb relations from structural topology.
- `_tokens_for_node` (method, [`readmenator/_concepts.py:101`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_concepts.py#L101)) `def _tokens_for_node(self, node)` - Return atomic noun tokens extracted from one file node.
- `_tokenize` (method, [`readmenator/_concepts.py:115`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_concepts.py#L115)) `def _tokenize(self, text)` - Split text atomically into normalised noun tokens.
- `_build_relations` (method, [`readmenator/_concepts.py:130`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_concepts.py#L130)) `def _build_relations(self, edges, file_to_concepts)` - Aggregate structural edges into concept verb relations.
- `_build_dialectic` (method, [`readmenator/_concepts.py:169`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_concepts.py#L169)) `def _build_dialectic(self, concepts, relations)` - Generate deterministic thesis/antithesis/synthesis prompts.
- `CodePropertyGraph` (class, [`readmenator/_cpg.py:16`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_cpg.py#L16)) `class CodePropertyGraph` - Generates a Code Property Graph (CPG) as JSON-LD for AI agent consumption.
- `__init__` (method, [`readmenator/_cpg.py:26`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_cpg.py#L26)) `def __init__(self, privacy_mode, cpg_context)`
- `generate` (method, [`readmenator/_cpg.py:30`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_cpg.py#L30)) `def generate(self, nodes, edges, resolved_edges, analysis, findings)` - Generate the CPG JSON-LD string embeddable in markdown.
- `_severity_counts` (method, [`readmenator/_cpg.py:147`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_cpg.py#L147)) `def _severity_counts(self, findings)`
- `_build_symbol_list` (method, [`readmenator/_cpg.py:153`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_cpg.py#L153)) `def _build_symbol_list(self, node)`
- `_compute_node_hash` (method, [`readmenator/_cpg.py:169`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_cpg.py#L169)) `def _compute_node_hash(node)`
- `DocumentationGenerator` (class, [`readmenator/_documentation.py:36`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py#L36)) `class DocumentationGenerator` - Builds the KNOWLEDGE_BASE.md document from scanned nodes and edges.
- `__init__` (method, [`readmenator/_documentation.py:48`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py#L48)) `def __init__(self, config)`
- `_ranking_version` (method, [`readmenator/_documentation.py:71`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py#L71)) `def _ranking_version(self)`
- `_get_git_commit` (method, [`readmenator/_documentation.py:89`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py#L89)) `def _get_git_commit()`
- `generate` (method, [`readmenator/_documentation.py:99`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py#L99)) `def generate(self, nodes, edges, resolved_edges, analysis, layers, findings, ana` - Render KNOWLEDGE_BASE.md.
- `_apply_context_budget` (method, [`readmenator/_documentation.py:217`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py#L217)) `def _apply_context_budget(self, content, nodes, edges, resolved_edges, analysis,`
- `_build_toc` (method, [`readmenator/_documentation.py:355`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py#L355)) `def _build_toc(self, nodes, analysis, layers, findings, analysis_v2, is_truncate`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 26
- Cross-boundary resolved imports (EXTRACTED): 84

## Connections

- [EXTRACTED] depends_on community 2 <-> 3 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_concepts.py.
- [EXTRACTED] depends_on community 3 <-> 0 (strength 0.9): Extracted import edge crosses communities: readmenator/_analytics.py imports readmenator/_config.py.
- [EXTRACTED] depends_on community 3 <-> 1 (strength 0.9): Extracted import edge crosses communities: readmenator/_analytics.py imports readmenator/_models.py.
- [EXTRACTED] depends_on community 3 <-> 4 (strength 0.9): Extracted import edge crosses communities: readmenator/_documentation.py imports readmenator/_flowcharts.py.
- [EXTRACTED] depends_on community 3 <-> 5 (strength 0.9): Extracted import edge crosses communities: readmenator/_documentation.py imports readmenator/_rank.py.

## Risks

- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) -> [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) via `subprocess` (0 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) -> [`readmenator/_mermaid.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_mermaid.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) -> [`readmenator/_cpg.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_cpg.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) -> [`readmenator/_flowcharts.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_flowcharts.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) -> [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_models.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) -> [`readmenator/_analytics.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) -> [`readmenator/_rank.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_rank.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) -> [`readmenator/_uml.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_uml.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) -> [`readmenator/_forcegraph.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_forcegraph.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) -> [`readmenator/_config.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_config.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) -> [`readmenator/_flowlayout.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_flowlayout.py) via `subprocess` (2 hops)

## Open Questions

- Why do 3 file(s) lack file-level docs (e.g. [`tests/test_concepts.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_concepts.py))? What purpose do they serve?
- Is the dangerous import `subprocess` in [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py) still required, or can it be isolated?
- What would break if the most connected file in readmenator: _pipeline changed?
- Should readmenator: _pipeline be split, given cohesion 0.25?

## Sources

- [`readmenator/_analytics.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_analytics.py)
- [`readmenator/_concepts.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_concepts.py)
- [`readmenator/_cpg.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_cpg.py)
- [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_documentation.py)
- [`readmenator/_embed.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_embed.py)
- [`readmenator/_exclusions.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_exclusions.py)
- [`readmenator/_exporter.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_exporter.py)
- [`readmenator/_pipeline.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_pipeline.py)
- [`readmenator/_provenance.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_provenance.py)
- [`readmenator/_scantext.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_scantext.py)
- [`readmenator/_uml.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_uml.py)
- [`readmenator/_yaralite.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/readmenator/_yaralite.py)
- [`tests/test_concepts.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_concepts.py)
- [`tests/test_cpg.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_cpg.py)
- [`tests/test_documentation.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_documentation.py)
- [`tests/test_exporter.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_exporter.py)
- [`tests/test_interactive_graph.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_interactive_graph.py)
- [`tests/test_uml.py`](https://github.com/grisuno/ReadMenator/blob/4f3af6cb5e3233e038c40af40e5fbc0b4595a5b2/tests/test_uml.py)
