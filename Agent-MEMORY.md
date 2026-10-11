# Project Memory

> Cross-session context for agents. Sections 1-6 are regenerated from the source tree with zero LLM tokens: declared rules are quoted verbatim with `file:line`, measured baselines come from the scan. Section 7 is written by agents and humans and is preserved across rebuilds.

Generated from 136 files at commit `ea8c0cbfd79a`. Read this first, then [`readmenator-wiki/index.md`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator-wiki/index.md), then `readmenator . ask "<question>"` for anything specific.

## 1. Purpose and domain

- What it is: A token-free, offline, production-grade polyglot codebase knowledge graph & architectural analyzer. ([`README.md:6`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/README.md#L6))
- Domain vocabulary (term, files): `readmenator` (89), `file` (78), `graph` (65), `node` (61), `files` (57), `symbols` (57), `imports` (54), `edges` (51), `nodes` (51), `symbol` (51), `build` (48), `import` (48), `all` (47), `set` (46), `project` (44)
- Subsystem `readmenator: _graphrag`: 40 files, core [`readmenator/_graphrag.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_graphrag.py): Zero-token GraphRAG index and retrieval for AI agents.
- Subsystem `readmenator/parsers`: 32 files, core [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_models.py): Data model types for the readmenator knowledge graph.
- Subsystem `readmenator: _diagrams`: 31 files, core [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_diagrams.py): Self-contained interactive system maps for the knowledge graph.
- Subsystem `readmenator: _pipeline`: 25 files, core [`readmenator/_pipeline.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_pipeline.py): AnalyzerFactory (lazy component construction) and DeepAnalysisRunner.
- Subsystem `readmenator: _agent_injector`: 5 files, core [`readmenator/_agent_injector.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_agent_injector.py): Injects KNOWLEDGE_BASE.md references into AI agent instruction files.
- Business rules that the code cannot show live in section 7: record them there.

## 2. Workflow

Detected commands:
- `python -m pytest -q` (pyproject.toml)
- `readmenator --help` (pyproject.toml [project.scripts])
- `readmenator-mcp --help` (pyproject.toml [project.scripts])
- `CI workflow main.yml` (.github/workflows/main.yml)
- `CI workflow publish.yml` (.github/workflows/publish.yml)
- `CI workflow static.yml` (.github/workflows/static.yml)
- `CI workflow validate-rules.yml` (.github/workflows/validate-rules.yml)

Session protocol:
1. Start: read this file, then `readmenator . fresh` (exit 1 means run `readmenator . --rebuild`).
2. Orient: [`readmenator-wiki/index.md`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator-wiki/index.md); for a question use `readmenator . ask "<question>"` (local = entities + sources, `--global` = community reports).
3. Before editing a file: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`.
4. After the change: run the tests above, then `readmenator . --rebuild` so the maps, wiki, and this file stay true.
5. End: record decisions, business rules, and gotchas with `readmenator . remember "<note>" --kind decision`.

## 3. Rules and constraints

Declared:
- Config is the single source of truth for all constants ([`CLAUDE.md:739`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L739))
- Symbol creation logic is not duplicated across parsers ([`CLAUDE.md:740`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L740))
- Docstring extraction lives once in LanguageParser base class ([`CLAUDE.md:741`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L741))
- File-level doc extraction lives once in PolyglotScanner ([`CLAUDE.md:742`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L742))
- All analysis thresholds in Config, never hardcoded ([`CLAUDE.md:743`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L743))
- Single Responsibility: each module has one job ([`CLAUDE.md:746`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L746))
- Open/Closed: add parsers/analyzers without modifying existing code ([`CLAUDE.md:747`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L747))
- Liskov Substitution: all parsers inherit from LanguageParser ([`CLAUDE.md:748`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L748))
- Interface Segregation: each contract exposes minimal surface ([`CLAUDE.md:749`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L749))
- Dependency Inversion: app depends on abstractions (Config, Scanner) ([`CLAUDE.md:750`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L750))
- No absolute paths in source code ([`CLAUDE.md:753`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L753))
- No network calls from the core scanner ([`CLAUDE.md:754`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L754))
- Symlinks rejected ([`CLAUDE.md:755`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L755))
- File size limits enforced ([`CLAUDE.md:756`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L756))
- Directory depth limits enforced ([`CLAUDE.md:757`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L757))
- All parsing exceptions caught ([`CLAUDE.md:758`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L758))
- No external API calls in any analysis or export module ([`CLAUDE.md:759`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L759))
- Pattern-based security analyzer with 18 language rule sets ([`CLAUDE.md:760`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L760))
- Privacy mode strips source snippets from output ([`CLAUDE.md:761`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L761))
- Fix any security issues found (symlinks, path traversal, size limits) ([`CLAUDE.md:790`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L790))
- Remove hardcoded values and move to Config if they are tuneable ([`CLAUDE.md:791`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L791))
- Update tests to cover new behaviors ([`CLAUDE.md:792`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L792))
- Keep the "Classs" pluralization fix intact ([`CLAUDE.md:793`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L793))
- Do not add absolute paths ([`CLAUDE.md:794`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L794))
- Do not add external dependencies to the core scanner ([`CLAUDE.md:795`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L795))
- Maintain backward compatibility of the CLI interface ([`CLAUDE.md:796`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L796))
- Update this CLAUDE.md and README.md for any contract changes ([`CLAUDE.md:797`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L797))
- Fix inline imports (move to top of file) ([`CLAUDE.md:798`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L798))
- Add type annotations to all function signatures ([`CLAUDE.md:799`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L799))
- Maintain strict separation of concerns. (`.cursorrules:5`)
- UI/presentation components must not contain business logic or database queries. (`.cursorrules:6`)
- Business logic must not depend on presentation or infrastructure details. (`.cursorrules:7`)
- Data access must be isolated behind repository interfaces. (`.cursorrules:8`)
- Keep files under 300 lines. Split larger files into cohesive modules. (`.cursorrules:9`)
- Never add absolute paths to source code. (`.cursorrules:10`)
- Never hardcode configuration values. Use the Config class. (`.cursorrules:11`)
- All new modules must have corresponding test files. (`.cursorrules:12`)
- Use type annotations on all function signatures. (`.cursorrules:13`)
- Follow the existing code style and naming conventions. (`.cursorrules:14`)

Measured baseline:
- Security findings at medium or above: 0 (see [`readmenator-agent/SECURITY.md`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator-agent/SECURITY.md)); do not add new ones.
- Dependency cycles: 0; layer violations: 1 (see [`readmenator-agent/GOTCHAS.md`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator-agent/GOTCHAS.md)).

## 4. Style norms

Declared:
- All progress/report messages use `logging.getLogger(__name__)` (never `print()`) ([`CLAUDE.md:764`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L764))
- User-facing output (query results, summaries) uses `print()` to stdout ([`CLAUDE.md:765`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L765))
- Logging format configured in `__main__.py` via `logging.basicConfig` ([`CLAUDE.md:766`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L766))
- Each module gets its own logger via `logger = logging.getLogger(__name__)` ([`CLAUDE.md:767`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L767))

Measured baseline:
- py: 135 files, 2516 symbols; docstrings on 52% of symbols; functions snake_case (95%); types PascalCase (100%); median file 189 lines, max 4050.
- js: 1 files, 35 symbols; docstrings on 100% of symbols; functions snake_case (80%); types PascalCase (40%); median file 5 lines, max 5.
- Tests: 49 files under tests; follow the existing naming (e.g. `test_agent_friendliness.py`).

## 5. Minimum deliverables

Declared:
- Tests named as `test_<contract>_<behavior>` (BDD style) ([`CLAUDE.md:770`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L770))
- Each module has its own test class ([`CLAUDE.md:771`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L771))
- Security behaviors tested explicitly ([`CLAUDE.md:772`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L772))
- Edge cases tested (empty files, syntax errors, symlinks) ([`CLAUDE.md:773`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L773))
- Integration tests validate end-to-end pipeline ([`CLAUDE.md:774`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L774))
- "Classs" regression test prevents re-introduction ([`CLAUDE.md:775`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L775))
- All new modules have complete contract test suites ([`CLAUDE.md:776`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L776))
- Mutation check after SDD+TDD+BDD: introduce one-line mutants (validation bypass, escaping bypass, ordering change); a killed mutant fails at least one test, a surviving mutant requires a stronger test before refactor ([`CLAUDE.md:777`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L777))
- Property-based parser tests skip cleanly when hypothesis is not installed (inert strategy placeholders, identity decorators) ([`CLAUDE.md:778`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L778))
- English only, no emojis, no prose comments, docstrings on every public and private function ([`CLAUDE.md:781`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L781))
- DRY and SOLID, one self-contained file per contract, production code with no placeholders or simplifications ([`CLAUDE.md:782`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L782))
- No hardcoded tuneables or magic numbers: every setting lives in Config ([`CLAUDE.md:783`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L783))
- No absolute paths, no network calls from analysis or export modules, all untrusted text escaped at the boundary ([`CLAUDE.md:784`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L784))
- Boy scout: any technical debt or security flaw found during the change is fixed without losing functionality ([`CLAUDE.md:785`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/CLAUDE.md#L785))

Measured baseline:
- Tests pass: `python -m pytest -q`.
- Docstring coverage stays at or above 52%.
- No new security findings at medium or above (current: 0).
- No new dependency cycles (current: 0).
- Files stay under 300 lines where possible (`readmenator . lint`).
- Docs refreshed: `readmenator . --rebuild`, and decisions recorded in section 7.

## 6. Risks to respect

- God nodes (changes ripple widely): [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_models.py), [`readmenator/_config.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_config.py), [`readmenator/_pipeline.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_pipeline.py), [`readmenator/_app.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_app.py), [`readmenator/parsers/__init__.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/parsers/__init__.py)
- Hotspots (complex and central): [`readmenator/_vendor/force-graph.min.js`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_vendor/force-graph.min.js), [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_diagrams.py), [`tests/test_parsers.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/tests/test_parsers.py), [`readmenator/_app.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_app.py), [`readmenator/_video.py`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator/_video.py)
- Full blast radius: [`readmenator-agent/GOTCHAS.md`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator-agent/GOTCHAS.md); findings: [`readmenator-agent/SECURITY.md`](https://github.com/grisuno/ReadMenator/blob/ea8c0cbfd79a2dc8c6de758e1ca0ededebd5f198/readmenator-agent/SECURITY.md).

## 7. Session log (preserved across rebuilds)

Append with `readmenator . remember "<note>" --kind <kind>` (kinds: business, decision, rule, workflow, style, deliverable, gotcha, todo, note) or the MCP tool `readmenator.remember`. Record business rules, decisions and their reasons, workflow changes, and anything the next session must not rediscover.

<!-- readmenator:memory:notes:begin -->
<!-- readmenator:memory:notes:end -->
