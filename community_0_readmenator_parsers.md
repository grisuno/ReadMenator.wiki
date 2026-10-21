# readmenator/parsers

*Community 0 | 37 files | cohesion 0.53*

## Definition

This community groups 37 file(s) rooted at `readmenator/parsers` with dominant language py (cohesion 0.53). Central symbols: `AnalysisResult`, `AnalysisResultV2`, `AssemblyParser`, `CParser`, `CSharpParser`, `ChangeImpact`, `CommunityResult`, `ConceptGraph`. Core file: [`tests/test_parsers_property.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/tests/test_parsers_property.py) (27 symbols). Documented purpose: Architecture layer rule engine: forbidden and warning edges between layers..

## Files

### `readmenator/parsers` (21 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`readmenator/parsers/__init__.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/__init__.py) | py | utility | 2 | yes |
| [`readmenator/parsers/_assembly.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_assembly.py) | py | utility | 2 | yes |
| [`readmenator/parsers/_base.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_base.py) | py | utility | 6 | yes |
| [`readmenator/parsers/_c.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_c.py) | py | utility | 3 | yes |
| [`readmenator/parsers/_csharp.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_csharp.py) | py | utility | 2 | yes |
| [`readmenator/parsers/_dart.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_dart.py) | py | utility | 2 | yes |
| [`readmenator/parsers/_elixir.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_elixir.py) | py | utility | 2 | yes |

### `tests` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_layer_rules.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/tests/test_layer_rules.py) | py | testing | 13 | no |
| [`tests/test_mermaid.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/tests/test_mermaid.py) | py | testing | 13 | no |
| [`tests/test_models.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/tests/test_models.py) | py | testing | 11 | no |
| [`tests/test_parsers_property.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/tests/test_parsers_property.py) | py | testing | 27 | yes |
| [`tests/test_rule_gen.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/tests/test_rule_gen.py) | py | testing | 10 | no |
| [`tests/test_sarif.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/tests/test_sarif.py) | py | testing | 10 | no |
| [`tests/test_scanner.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/tests/test_scanner.py) | py | testing | 21 | no |

### `readmenator` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`readmenator/_layer_rules.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_layer_rules.py) | py | business_logic | 4 | yes |
| [`readmenator/_mermaid.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_mermaid.py) | py | utility | 4 | yes |
| [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py) | py | business_logic | 23 | yes |
| [`readmenator/_rule_gen.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_rule_gen.py) | py | business_logic | 9 | yes |
| [`readmenator/_sarif.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_sarif.py) | py | utility | 5 | yes |
| [`readmenator/_scanner.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_scanner.py) | py | utility | 14 | yes |

*... and 17 more files in this community.*


## Key Symbols

- `LayerRuleEngine` (class, [`readmenator/_layer_rules.py:11`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_layer_rules.py#L11)) `class LayerRuleEngine` - Architectural layer violation detection engine.
- `__init__` (method, [`readmenator/_layer_rules.py:36`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_layer_rules.py#L36)) `def __init__(self, config)`
- `detect_violations` (method, [`readmenator/_layer_rules.py:39`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_layer_rules.py#L39)) `def detect_violations(self, nodes, edges, resolved_edges, layers)` - Detect architectural layer violations.
- `violation_summary` (method, [`readmenator/_layer_rules.py:111`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_layer_rules.py#L111)) `def violation_summary(violations)` - Summarise violations by severity.
- `MermaidRenderer` (class, [`readmenator/_mermaid.py:17`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_mermaid.py#L17)) `class MermaidRenderer` - Renders a knowledge graph to Mermaid JS flowchart syntax.
- `__init__` (method, [`readmenator/_mermaid.py:26`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_mermaid.py#L26)) `def __init__(self, max_nodes, max_symbols_per_file, module_style, class_style, f` - Initialise rendering budgets and styles.
- `_sanitize_id` (method, [`readmenator/_mermaid.py:75`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_mermaid.py#L75)) `def _sanitize_id(node_id)` - Convert *node_id* to a Mermaid-safe identifier.
- `render` (method, [`readmenator/_mermaid.py:86`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_mermaid.py#L86)) `def render(self, nodes, edges, resolved_edges, analysis)` - Produce a Mermaid flowchart string and a truncation flag.
- `Symbol` (class, [`readmenator/_models.py:18`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L18)) `class Symbol` - A single code symbol extracted from a source file.
- `Node` (class, [`readmenator/_models.py:37`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L37)) `class Node` - A file node in the knowledge graph, containing its symbols.
- `Edge` (class, [`readmenator/_models.py:58`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L58)) `class Edge` - A directed relationship between two nodes in the knowledge graph.
- `SecurityFinding` (class, [`readmenator/_models.py:77`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L77)) `class SecurityFinding` - A security-relevant pattern detected in a source file.
- `pluralize_symbol_kind` (function, [`readmenator/_models.py:101`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L101)) `def pluralize_symbol_kind(kind, plural_map)` - Return the plural form of *kind* according to *plural_map*.
- `CommunityResult` (class, [`readmenator/_models.py:111`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L111)) `class CommunityResult` - Result of community detection on the import graph.
- `AnalysisResult` (class, [`readmenator/_models.py:130`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L130)) `class AnalysisResult` - Complete graph analysis output.
- `TaintPath` (class, [`readmenator/_models.py:151`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L151)) `class TaintPath` - A taint propagation path from source to sink through the import graph.
- `TaintAnalysisResult` (class, [`readmenator/_models.py:172`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L172)) `class TaintAnalysisResult` - Complete taint propagation analysis output.
- `DependencyCycle` (class, [`readmenator/_models.py:187`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L187)) `class DependencyCycle` - A cycle detected in the resolved import graph.
- `ChangeImpact` (class, [`readmenator/_models.py:200`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L200)) `class ChangeImpact` - Change impact analysis for a single file.
- `HotspotResult` (class, [`readmenator/_models.py:217`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L217)) `class HotspotResult` - A hotspot file combining complexity and centrality metrics.
- `SuggestedRule` (class, [`readmenator/_models.py:238`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L238)) `class SuggestedRule` - A suggested linting/security rule derived from code patterns.
- `LayerViolation` (class, [`readmenator/_models.py:263`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L263)) `class LayerViolation` - A detected architectural layer violation.
- `AnalysisResultV2` (class, [`readmenator/_models.py:284`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L284)) `class AnalysisResultV2` - Extended analysis result combining all new analysis modules.
- `DataflowIssue` (class, [`readmenator/_models.py:309`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L309)) `class DataflowIssue` - A procedural intra-function dataflow finding.
- `LinterViolation` (class, [`readmenator/_models.py:332`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L332)) `class LinterViolation` - A violation detected by the architecture linter.
- `DeadCodeReport` (class, [`readmenator/_models.py:349`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L349)) `class DeadCodeReport` - A dead code symbol identified by the stripper.
- `RefactoringAction` (class, [`readmenator/_models.py:366`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L366)) `class RefactoringAction` - A single refactoring action within a plan.
- `RefactoringPlan` (class, [`readmenator/_models.py:387`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L387)) `class RefactoringPlan` - A complete refactoring plan for a monolithic file.
- `ConceptNode` (class, [`readmenator/_models.py:404`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L404)) `class ConceptNode` - A semantic noun node in the concept graph.
- `ConceptRelation` (class, [`readmenator/_models.py:421`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py#L421)) `class ConceptRelation` - A verb edge between two concept noun nodes.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 101
- Cross-boundary resolved imports (EXTRACTED): 103

## Connections

- [EXTRACTED] depends_on community 3 <-> 0 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_models.py.
- [EXTRACTED] depends_on community 2 <-> 0 (strength 0.9): Extracted import edge crosses communities: readmenator/_agent_output.py imports readmenator/_models.py.
- [EXTRACTED] depends_on community 4 <-> 0 (strength 0.9): Extracted import edge crosses communities: readmenator/_analytics.py imports readmenator/_models.py.
- [EXTRACTED] depends_on community 6 <-> 0 (strength 0.9): Extracted import edge crosses communities: readmenator/_apidocs.py imports readmenator/_models.py.
- [EXTRACTED] depends_on community 1 <-> 0 (strength 0.9): Extracted import edge crosses communities: readmenator/_app.py imports readmenator/_models.py.
- [EXTRACTED] depends_on community 5 <-> 0 (strength 0.9): Extracted import edge crosses communities: readmenator/_diagrams.py imports readmenator/_models.py.

## Risks

- [taint high] [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_diagrams.py) -> [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_documentation.py) -> [`readmenator/_mermaid.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_mermaid.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_documentation.py) -> [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py) via `subprocess` (1 hops)

## Open Questions

- Why do 7 file(s) lack file-level docs (e.g. [`tests/test_layer_rules.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/tests/test_layer_rules.py))? What purpose do they serve?
- What would break if the most connected file in readmenator/parsers changed?
- Should readmenator/parsers be split, given cohesion 0.53?

## Sources

- [`readmenator/_layer_rules.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_layer_rules.py)
- [`readmenator/_mermaid.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_mermaid.py)
- [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_models.py)
- [`readmenator/_rule_gen.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_rule_gen.py)
- [`readmenator/_sarif.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_sarif.py)
- [`readmenator/_scanner.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_scanner.py)
- [`readmenator/_taint.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/_taint.py)
- [`readmenator/parsers/__init__.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/__init__.py)
- [`readmenator/parsers/_assembly.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_assembly.py)
- [`readmenator/parsers/_base.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_base.py)
- [`readmenator/parsers/_c.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_c.py)
- [`readmenator/parsers/_csharp.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_csharp.py)
- [`readmenator/parsers/_dart.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_dart.py)
- [`readmenator/parsers/_elixir.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_elixir.py)
- [`readmenator/parsers/_gdscript.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_gdscript.py)
- [`readmenator/parsers/_go.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_go.py)
- [`readmenator/parsers/_java.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_java.py)
- [`readmenator/parsers/_javascript.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_javascript.py)
- [`readmenator/parsers/_kotlin.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_kotlin.py)
- [`readmenator/parsers/_lua.py`](https://github.com/grisuno/ReadMenator/blob/dac48f868722620f0d01dac0d33102c5a514c03c/readmenator/parsers/_lua.py)
- *... and 17 more*
