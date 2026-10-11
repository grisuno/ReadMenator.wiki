# readmenator: _diagrams

*Community 3 | 22 files | cohesion 0.33*

## Definition

This community groups 22 file(s) rooted at `readmenator` with dominant language py (cohesion 0.33). Central symbols: `ArchitectureLinter`, `Backdrop`, `CinematicVideoRenderer`, `CursorRulesGenerator`, `DeadCodeStripper`, `DirectoryWatcher`, `DocsSitePublisher`, `GitHubWikiPublisher`. Core file: [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_diagrams.py) (91 symbols). Documented purpose: Launcher shim that runs the readmenator CLI from a source checkout..

## Files

### `readmenator` (12 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`readmenator/__main__.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/__main__.py) | py | utility | 3 | yes |
| [`readmenator/_app.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py) | py | utility | 75 | yes |
| [`readmenator/_cursorrules_generator.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_cursorrules_generator.py) | py | utility | 8 | yes |
| [`readmenator/_dead_code.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_dead_code.py) | py | utility | 5 | yes |
| [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_diagrams.py) | py | utility | 91 | yes |
| [`readmenator/_gh_wiki.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_gh_wiki.py) | py | utility | 18 | yes |
| [`readmenator/_layers.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_layers.py) | py | utility | 7 | yes |
| [`readmenator/_linter.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_linter.py) | py | utility | 8 | yes |
| [`readmenator/_mcp_server.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_mcp_server.py) | py | utility | 64 | yes |
| [`readmenator/_video.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_video.py) | py | utility | 76 | yes |

### `tests` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_codeboarding.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_codeboarding.py) | py | testing | 31 | yes |
| [`tests/test_cursorrules.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_cursorrules.py) | py | testing | 12 | yes |
| [`tests/test_dead_code.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_dead_code.py) | py | testing | 15 | yes |
| [`tests/test_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_diagrams.py) | py | testing | 72 | yes |
| [`tests/test_gh_wiki.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_gh_wiki.py) | py | testing | 17 | yes |
| [`tests/test_integration.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_integration.py) | py | testing | 16 | no |
| [`tests/test_linter.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_linter.py) | py | testing | 14 | yes |
| [`tests/test_mcp_server.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_mcp_server.py) | py | testing | 25 | yes |
| [`tests/test_video.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_video.py) | py | testing | 18 | yes |

### `.` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`readmenator.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator.py) | py | utility | 0 | yes |

*... and 2 more files in this community.*


## Key Symbols

- `build_parser` (function, [`readmenator/__main__.py:18`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/__main__.py#L18)) `def build_parser()`
- `_run_tests` (function, [`readmenator/__main__.py:133`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/__main__.py#L133)) `def _run_tests()`
- `main` (function, [`readmenator/__main__.py:148`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/__main__.py#L148)) `def main()`
- `readmenatorApplication` (class, [`readmenator/_app.py:50`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L50)) `class readmenatorApplication`
- `__init__` (method, [`readmenator/_app.py:51`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L51)) `def __init__(self, config)`
- `_scan` (method, [`readmenator/_app.py:60`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L60)) `def _scan(self, target_dir)`
- `_scan_with_content` (method, [`readmenator/_app.py:68`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L68)) `def _scan_with_content(self, target_dir)`
- `_resolve_imports` (method, [`readmenator/_app.py:78`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L78)) `def _resolve_imports(self, nodes, edges, target_dir)`
- `run` (method, [`readmenator/_app.py:97`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L97)) `def run(self, target_dir, resolve_imports, run_analysis, run_security, run_v2_an`
- `check_freshness` (method, [`readmenator/_app.py:245`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L245)) `def check_freshness(self, target_dir)` - Compare the MANIFEST source fingerprint against the current sources.
- `_maybe_refresh_pages` (method, [`readmenator/_app.py:272`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L272)) `def _maybe_refresh_pages(self, root)` - Refresh the static docs site when a previous ``pages`` run created it.
- `_maybe_publish_github_wiki` (method, [`readmenator/_app.py:290`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L290)) `def _maybe_publish_github_wiki(self, root)` - Publish generated docs to the GitHub wiki on every run of a git checkout.
- `publish_github_wiki` (method, [`readmenator/_app.py:308`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L308)) `def publish_github_wiki(self, target_dir, dry_run)` - Mirror the generated wiki, agent docs, and knowledge base to the GitHub wiki.
- `_write_sidecar_outputs` (method, [`readmenator/_app.py:322`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L322)) `def _write_sidecar_outputs(self, root, findings, analysis_v2)`
- `_inject_readme_link` (method, [`readmenator/_app.py:348`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L348)) `def _inject_readme_link(self, root)`
- `_inject_agent_files` (method, [`readmenator/_app.py:356`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L356)) `def _inject_agent_files(self, root)`
- `generate_uml_code` (method, [`readmenator/_app.py:364`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L364)) `def generate_uml_code(self, target_dir, language, output_path)`
- `_log_summary` (method, [`readmenator/_app.py:376`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L376)) `def _log_summary(self, nodes, edges, root, resolved_edges, analysis, layer_summa`
- `update` (method, [`readmenator/_app.py:431`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L431)) `def update(self, target_dir, run_security)`
- `_scan_for_cache` (method, [`readmenator/_app.py:536`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L536)) `def _scan_for_cache(self, root, cache)`
- `query` (method, [`readmenator/_app.py:554`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L554)) `def query(self, target_dir, question)`
- `explain` (method, [`readmenator/_app.py:559`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L559)) `def explain(self, target_dir, symbol_name)`
- `find_path` (method, [`readmenator/_app.py:571`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L571)) `def find_path(self, target_dir, symbol_a, symbol_b)`
- `summary` (method, [`readmenator/_app.py:584`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L584)) `def summary(self, target_dir)`
- `rank_query` (method, [`readmenator/_app.py:589`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L589)) `def rank_query(self, target_dir, query, top_n)` - Run a ranked query against the knowledge graph.
- `rebuild` (method, [`readmenator/_app.py:619`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L619)) `def rebuild(self, target_dir, run_security)`
- `analyze` (method, [`readmenator/_app.py:622`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L622)) `def analyze(self, target_dir)`
- `export_json` (method, [`readmenator/_app.py:626`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L626)) `def export_json(self, target_dir, output_path)`
- `export_html` (method, [`readmenator/_app.py:643`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L643)) `def export_html(self, target_dir, output_path)`
- `export_svg` (method, [`readmenator/_app.py:654`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py#L654)) `def export_svg(self, target_dir, output_path)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 36
- Cross-boundary resolved imports (EXTRACTED): 70

## Connections

- [EXTRACTED] depends_on community 4 <-> 3 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_app.py.
- [EXTRACTED] depends_on community 3 <-> 0 (strength 0.9): Extracted import edge crosses communities: readmenator/__main__.py imports readmenator/_config.py.
- [EXTRACTED] depends_on community 3 <-> 2 (strength 0.9): Extracted import edge crosses communities: readmenator/_app.py imports readmenator/_bundlegraph.py.
- [EXTRACTED] depends_on community 3 <-> 1 (strength 0.9): Extracted import edge crosses communities: readmenator/_app.py imports readmenator/_models.py.
- [INFERRED] bridges community 3 <-> 4 (strength 0.5): Inferred cross-community bridge: readmenator.py reaches tests/test_agent_injector.py in 5 hops.
- [INFERRED] bridges community 3 <-> 2 (strength 0.5): Inferred cross-community bridge: readmenator.py reaches tests/test_graphlayout.py in 5 hops.
- [INFERRED] bridges community 3 <-> 4 (strength 0.5): Inferred cross-community bridge: readmenator.py reaches tests/test_readme_injector.py in 5 hops.
- [INFERRED] shares_context community 3 <-> 5 (strength 0.5): Inferred shared context (language py and layer utility) with no import path between community 3 (readmenator: _diagrams) and community 5 (orphans).

## Risks

- [taint high] [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_diagrams.py) -> [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_diagrams.py) via `subprocess` (0 hops)
- [taint high] [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_diagrams.py) -> [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_models.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_diagrams.py) -> [`readmenator/_config.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_config.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_diagrams.py) -> [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_category.py) via `subprocess` (2 hops)

## Open Questions

- Why do 1 file(s) lack file-level docs (e.g. [`tests/test_integration.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_integration.py))? What purpose do they serve?
- Is the dangerous import `subprocess` in [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_diagrams.py) still required, or can it be isolated?
- What would break if the most connected file in readmenator: _diagrams changed?
- Should readmenator: _diagrams be split, given cohesion 0.33?

## Sources

- [`readmenator.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator.py)
- [`readmenator/__main__.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/__main__.py)
- [`readmenator/_app.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_app.py)
- [`readmenator/_cursorrules_generator.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_cursorrules_generator.py)
- [`readmenator/_dead_code.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_dead_code.py)
- [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_diagrams.py)
- [`readmenator/_gh_wiki.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_gh_wiki.py)
- [`readmenator/_layers.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_layers.py)
- [`readmenator/_linter.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_linter.py)
- [`readmenator/_mcp_server.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_mcp_server.py)
- [`readmenator/_video.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_video.py)
- [`readmenator/_watcher.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_watcher.py)
- [`readmenator/_yaralite.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/readmenator/_yaralite.py)
- [`tests/test_codeboarding.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_codeboarding.py)
- [`tests/test_cursorrules.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_cursorrules.py)
- [`tests/test_dead_code.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_dead_code.py)
- [`tests/test_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_diagrams.py)
- [`tests/test_gh_wiki.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_gh_wiki.py)
- [`tests/test_integration.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_integration.py)
- [`tests/test_linter.py`](https://github.com/grisuno/ReadMenator/blob/82e48da8855ccebd66f41cc647e3efaa34142fe7/tests/test_linter.py)
- *... and 2 more*
