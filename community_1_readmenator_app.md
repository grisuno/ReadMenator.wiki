# readmenator: _app

*Community 1 | 30 files | cohesion 0.35*

## Definition

This community groups 30 file(s) rooted at `readmenator` with dominant language py (cohesion 0.35). Central symbols: `Bm25Index`, `Category`, `CompositeRanker`, `DirectoryWatcher`, `DocProjection`, `DocsBranchPublisher`, `DocsBranchResult`, `EdgeInfo`. Core file: [`readmenator/_app.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py) (93 symbols). Documented purpose: Launcher shim that runs the readmenator CLI from a source checkout..

## Files

### `readmenator` (16 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`readmenator/__init__.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/__init__.py) | py | utility | 0 | yes |
| [`readmenator/__main__.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/__main__.py) | py | utility | 3 | yes |
| [`readmenator/_app.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py) | py | utility | 93 | yes |
| [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_category.py) | py | utility | 26 | yes |
| [`readmenator/_docbranch.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_docbranch.py) | py | utility | 12 | yes |
| [`readmenator/_explain.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_explain.py) | py | utility | 3 | yes |
| [`readmenator/_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_graphrag.py) | py | utility | 53 | yes |
| [`readmenator/_hypotheses.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_hypotheses.py) | py | utility | 10 | yes |
| [`readmenator/_mcp_server.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_mcp_server.py) | py | utility | 78 | yes |

### `tests` (12 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_components.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_components.py) | py | testing | 37 | yes |
| [`tests/test_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_diagrams.py) | py | testing | 76 | yes |
| [`tests/test_docbranch.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_docbranch.py) | py | testing | 37 | yes |
| [`tests/test_gh_wiki.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_gh_wiki.py) | py | testing | 17 | yes |
| [`tests/test_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_graphrag.py) | py | testing | 28 | yes |
| [`tests/test_htmlpack.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_htmlpack.py) | py | testing | 18 | yes |
| [`tests/test_integration.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_integration.py) | py | testing | 16 | no |
| [`tests/test_mcp_server.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_mcp_server.py) | py | testing | 30 | yes |
| [`tests/test_query.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_query.py) | py | testing | 18 | no |

### `.` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`readmenator.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator.py) | py | utility | 0 | yes |

### `readmenator/_schemas` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`readmenator/_schemas/__init__.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_schemas/__init__.py) | py | utility | 3 | yes |

*... and 10 more files in this community.*


## Key Symbols

- `build_parser` (function, [`readmenator/__main__.py:18`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/__main__.py#L18)) `def build_parser()`
- `_run_tests` (function, [`readmenator/__main__.py:142`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/__main__.py#L142)) `def _run_tests()`
- `main` (function, [`readmenator/__main__.py:157`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/__main__.py#L157)) `def main()`
- `readmenatorApplication` (class, [`readmenator/_app.py:58`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L58)) `class readmenatorApplication`
- `__init__` (method, [`readmenator/_app.py:59`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L59)) `def __init__(self, config)`
- `ingest_receipts` (method, [`readmenator/_app.py:68`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L68)) `def ingest_receipts(self, target_dir, receipts_dir)` - Ingest deploynator release receipts into the release layer.
- `_scan` (method, [`readmenator/_app.py:97`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L97)) `def _scan(self, target_dir)`
- `_scan_with_content` (method, [`readmenator/_app.py:105`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L105)) `def _scan_with_content(self, target_dir)`
- `_resolve_imports` (method, [`readmenator/_app.py:115`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L115)) `def _resolve_imports(self, nodes, edges, target_dir)`
- `_apply_project_config` (method, [`readmenator/_app.py:134`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L134)) `def _apply_project_config(self, target_dir)` - Ensure readmenator.toml exists and adopt it as project truth.
- `_write_viewer_config` (method, [`readmenator/_app.py:165`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L165)) `def _write_viewer_config(self, root)` - Write maps config.json from the effective config (never fatal).
- `run` (method, [`readmenator/_app.py:183`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L183)) `def run(self, target_dir, resolve_imports, run_analysis, run_security, run_v2_an`
- `check_freshness` (method, [`readmenator/_app.py:337`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L337)) `def check_freshness(self, target_dir)` - Compare the MANIFEST source fingerprint against the current sources.
- `_maybe_refresh_pages` (method, [`readmenator/_app.py:364`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L364)) `def _maybe_refresh_pages(self, root)` - Refresh the static docs site when a previous ``pages`` run created it.
- `_maybe_publish_github_wiki` (method, [`readmenator/_app.py:382`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L382)) `def _maybe_publish_github_wiki(self, root)` - Publish generated docs to the GitHub wiki on every run of a git checkout.
- `publish_github_wiki` (method, [`readmenator/_app.py:400`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L400)) `def publish_github_wiki(self, target_dir, dry_run)` - Mirror the generated wiki, agent docs, and knowledge base to the GitHub wiki.
- `_write_sidecar_outputs` (method, [`readmenator/_app.py:416`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L416)) `def _write_sidecar_outputs(self, root, findings, analysis_v2)`
- `_write_folder_readmes` (method, [`readmenator/_app.py:442`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L442)) `def _write_folder_readmes(self, root)` - Write README.md into every generated readmenator-* folder (never fatal).
- `_inject_readme_link` (method, [`readmenator/_app.py:457`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L457)) `def _inject_readme_link(self, root)`
- `_inject_agent_files` (method, [`readmenator/_app.py:465`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L465)) `def _inject_agent_files(self, root)`
- `generate_uml_code` (method, [`readmenator/_app.py:473`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L473)) `def generate_uml_code(self, target_dir, language, output_path)`
- `_log_summary` (method, [`readmenator/_app.py:485`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L485)) `def _log_summary(self, nodes, edges, root, resolved_edges, analysis, layer_summa`
- `update` (method, [`readmenator/_app.py:540`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L540)) `def update(self, target_dir, run_security)`
- `_scan_for_cache` (method, [`readmenator/_app.py:656`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L656)) `def _scan_for_cache(self, root, cache)`
- `query` (method, [`readmenator/_app.py:674`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L674)) `def query(self, target_dir, question)`
- `explain` (method, [`readmenator/_app.py:679`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L679)) `def explain(self, target_dir, symbol_name)`
- `find_path` (method, [`readmenator/_app.py:691`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L691)) `def find_path(self, target_dir, symbol_a, symbol_b)`
- `summary` (method, [`readmenator/_app.py:704`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L704)) `def summary(self, target_dir)`
- `rank_query` (method, [`readmenator/_app.py:709`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L709)) `def rank_query(self, target_dir, query, top_n)` - Run a ranked query against the knowledge graph.
- `rebuild` (method, [`readmenator/_app.py:739`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py#L739)) `def rebuild(self, target_dir, run_security)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 53
- Cross-boundary resolved imports (EXTRACTED): 99

## Connections

- [EXTRACTED] depends_on community 1 <-> 0 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_config.py.
- [EXTRACTED] depends_on community 1 <-> 4 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_project_config.py.
- [EXTRACTED] depends_on community 1 <-> 3 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_components.py.
- [EXTRACTED] depends_on community 1 <-> 5 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_symindex.py.
- [EXTRACTED] depends_on community 1 <-> 2 (strength 0.9): Extracted import edge crosses communities: readmenator/__init__.py imports readmenator/_models.py.
- [EXTRACTED] depends_on community 1 <-> 6 (strength 0.9): Extracted import edge crosses communities: readmenator/_app.py imports readmenator/_resolver.py.

## Risks

- [taint high] [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_diagrams.py) -> [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_category.py) via `subprocess` (2 hops)
- [taint high] [`readmenator/_docbranch.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_docbranch.py) -> [`readmenator/_docbranch.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_docbranch.py) via `subprocess` (0 hops)
- [taint high] [`readmenator/_docbranch.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_docbranch.py) -> [`readmenator/_gitmeta.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_gitmeta.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_docbranch.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_docbranch.py) -> [`readmenator/_config.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_config.py) via `subprocess` (1 hops)
- [taint high] [`readmenator/_documentation.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_documentation.py) -> [`readmenator/_rank.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_rank.py) via `subprocess` (1 hops)
- [layer strict] [`tests/test_components.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_components.py) (testing) -> [`readmenator/_components.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_components.py) (presentation)

## Open Questions

- Why do 3 file(s) lack file-level docs (e.g. [`tests/test_integration.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_integration.py))? What purpose do they serve?
- Is the dangerous import `subprocess` in [`readmenator/_docbranch.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_docbranch.py) still required, or can it be isolated?
- What would break if the most connected file in readmenator: _app changed?
- Should readmenator: _app be split, given cohesion 0.35?

## Sources

- [`readmenator.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator.py)
- [`readmenator/__init__.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/__init__.py)
- [`readmenator/__main__.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/__main__.py)
- [`readmenator/_app.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_app.py)
- [`readmenator/_category.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_category.py)
- [`readmenator/_docbranch.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_docbranch.py)
- [`readmenator/_explain.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_explain.py)
- [`readmenator/_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_graphrag.py)
- [`readmenator/_hypotheses.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_hypotheses.py)
- [`readmenator/_mcp_server.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_mcp_server.py)
- [`readmenator/_projections.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_projections.py)
- [`readmenator/_query.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_query.py)
- [`readmenator/_rank.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_rank.py)
- [`readmenator/_receipts.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_receipts.py)
- [`readmenator/_schemas/__init__.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_schemas/__init__.py)
- [`readmenator/_uncertainty.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_uncertainty.py)
- [`readmenator/_watcher.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_watcher.py)
- [`readmenator/_yaralite.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/readmenator/_yaralite.py)
- [`tests/test_components.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_components.py)
- [`tests/test_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/a9971f32292f5649cb48179072ebe2b6b0d2f747/tests/test_diagrams.py)
- *... and 10 more*
