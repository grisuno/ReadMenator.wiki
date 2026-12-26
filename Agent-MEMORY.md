# Project Memory

> Cross-session context for agents. Sections 1-6 are regenerated from the source tree with zero LLM tokens: declared rules are quoted verbatim with `file:line`, measured baselines come from the scan. Section 7 is written by agents and humans and is preserved across rebuilds.

Generated from 177 files at commit `28025c3bbde9`. Read this first, then [`readmenator-wiki/index.md`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator-wiki/index.md), then `readmenator . ask "<question>"` for anything specific.

## 1. Purpose and domain

- What it is: A token-free, offline, production-grade polyglot codebase knowledge graph & architectural analyzer. ([`README.md:7`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/README.md#L7))
- Domain vocabulary (term, files): `readmenator` (122), `file` (108), `graph` (80), `files` (78), `project` (72), `node` (68), `one` (66), `config` (66), `edges` (63), `set` (63), `path` (62), `without` (62), `symbols` (62), `build` (59), `text` (59)
- Subsystem `readmenator: _uml`: 39 files, core [`readmenator/_uml.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_uml.py): UML class diagram renderer (Mermaid classDiagram) and 12-language stub generator.
- Subsystem `readmenator/parsers`: 30 files, core [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_models.py): Data model types for the readmenator knowledge graph.
- Subsystem `readmenator: _app`: 28 files, core [`readmenator/_app.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_app.py): Application orchestrator: scan, resolve, analyze, and write every output.
- Subsystem `readmenator: _pipeline`: 25 files, core [`readmenator/_pipeline.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_pipeline.py): AnalyzerFactory (lazy component construction) and DeepAnalysisRunner.
- Subsystem `readmenator: _diagrams`: 20 files, core [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_diagrams.py): Self-contained interactive system maps for the knowledge graph.
- Subsystem `readmenator: _flowcharts`: 17 files, core [`readmenator/_flowcharts.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_flowcharts.py): Architecture and execution-flow Mermaid diagrams from static structure.
- Subsystem `readmenator: _video`: 14 files, core [`readmenator/_video.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_video.py): Cinematic codebase overview video, general purpose.
- Business rules that the code cannot show live in section 7: record them there.

## 2. Workflow

Detected commands:
- `python -m pytest -q` (pyproject.toml)
- `readmenator --help` (pyproject.toml [project.scripts])
- `readmenator-mcp --help` (pyproject.toml [project.scripts])
- `CI workflow main.yml` (.github/workflows/main.yml)
- `CI workflow pages.yml` (.github/workflows/pages.yml)
- `CI workflow publish.yml` (.github/workflows/publish.yml)
- `CI workflow validate-rules.yml` (.github/workflows/validate-rules.yml)

Session protocol:
1. Start: read this file, then `readmenator . fresh` (exit 1 means run `readmenator . --rebuild`).
2. Orient: [`readmenator-wiki/index.md`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator-wiki/index.md); for a question use `readmenator . ask "<question>"` (local = entities + sources, `--global` = community reports).
3. Before editing a file: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`.
4. After the change: run the tests above, then `readmenator . --rebuild` so the maps, wiki, and this file stay true.
5. End: record decisions, business rules, and gotchas with `readmenator . remember "<note>" --kind decision`.

## 3. Rules and constraints

Declared:
- Config is the single source of truth for all constants ([`CLAUDE.md:928`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L928))
- Symbol creation logic is not duplicated across parsers ([`CLAUDE.md:929`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L929))
- Docstring extraction lives once in LanguageParser base class ([`CLAUDE.md:930`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L930))
- File-level doc extraction lives once in PolyglotScanner ([`CLAUDE.md:931`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L931))
- All analysis thresholds in Config, never hardcoded ([`CLAUDE.md:932`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L932))
- Single Responsibility: each module has one job ([`CLAUDE.md:935`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L935))
- Open/Closed: add parsers/analyzers without modifying existing code ([`CLAUDE.md:936`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L936))
- Liskov Substitution: all parsers inherit from LanguageParser ([`CLAUDE.md:937`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L937))
- Interface Segregation: each contract exposes minimal surface ([`CLAUDE.md:938`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L938))
- Dependency Inversion: app depends on abstractions (Config, Scanner) ([`CLAUDE.md:939`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L939))
- No absolute paths in source code ([`CLAUDE.md:942`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L942))
- No network calls from the core scanner ([`CLAUDE.md:943`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L943))
- Symlinks rejected ([`CLAUDE.md:944`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L944))
- File size limits enforced ([`CLAUDE.md:945`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L945))
- Directory depth limits enforced ([`CLAUDE.md:946`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L946))
- All parsing exceptions caught ([`CLAUDE.md:947`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L947))
- No external API calls in any analysis or export module ([`CLAUDE.md:948`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L948))
- Pattern-based security analyzer with 18 language rule sets ([`CLAUDE.md:949`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L949))
- Privacy mode strips source snippets from output ([`CLAUDE.md:950`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L950))
- Fix any security issues found (symlinks, path traversal, size limits) ([`CLAUDE.md:979`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L979))
- Remove hardcoded values and move to Config if they are tuneable ([`CLAUDE.md:980`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L980))
- Update tests to cover new behaviors ([`CLAUDE.md:981`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L981))
- Keep the "Classs" pluralization fix intact ([`CLAUDE.md:982`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L982))
- Do not add absolute paths ([`CLAUDE.md:983`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L983))
- Do not add external dependencies to the core scanner ([`CLAUDE.md:984`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L984))
- Maintain backward compatibility of the CLI interface ([`CLAUDE.md:985`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L985))
- Update this CLAUDE.md and README.md for any contract changes ([`CLAUDE.md:986`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L986))
- Fix inline imports (move to top of file) ([`CLAUDE.md:987`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L987))
- Add type annotations to all function signatures ([`CLAUDE.md:988`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L988))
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
- Security findings at medium or above: 0 (see [`readmenator-agent/SECURITY.md`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator-agent/SECURITY.md)); do not add new ones.
- Dependency cycles: 0; layer violations: 13 (see [`readmenator-agent/GOTCHAS.md`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator-agent/GOTCHAS.md)).

## 4. Style norms

Declared:
- English only, no emojis, docstrings on every function, no code comments. ([`AGENTS.md:39`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/AGENTS.md#L39))
- Standard library only; no new runtime dependencies. ([`AGENTS.md:40`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/AGENTS.md#L40))
- Every tuneable goes in `Config`; every output path comes from Config. ([`AGENTS.md:41`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/AGENTS.md#L41))
- One module per contract and one `tests/test_<contract>.py` per module. ([`AGENTS.md:42`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/AGENTS.md#L42))
- Escape untrusted text at the boundary; refuse symlinks; bound every loop. ([`AGENTS.md:43`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/AGENTS.md#L43))
- Never commit generated artifacts unless the task explicitly asks. ([`AGENTS.md:44`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/AGENTS.md#L44))
- Update [`CLAUDE.md`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md) and [`CHANGELOG.md`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CHANGELOG.md) when a contract changes. ([`AGENTS.md:45`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/AGENTS.md#L45))
- All progress/report messages use `logging.getLogger(__name__)` (never `print()`) ([`CLAUDE.md:953`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L953))
- User-facing output (query results, summaries) uses `print()` to stdout ([`CLAUDE.md:954`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L954))
- Logging format configured in `__main__.py` via `logging.basicConfig` ([`CLAUDE.md:955`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L955))
- Each module gets its own logger via `logger = logging.getLogger(__name__)` ([`CLAUDE.md:956`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L956))

Measured baseline:
- py: 175 files, 3547 symbols; docstrings on 58% of symbols; functions snake_case (96%); types PascalCase (100%); median file 208 lines, max 4258.
- js: 1 files, 35 symbols; docstrings on 100% of symbols; functions snake_case (80%); types PascalCase (40%); median file 5 lines, max 5.
- sh: 1 files, 1 symbols; docstrings on 100% of symbols; functions snake_case (100%); median file 42 lines, max 42.
- Tests: 63 files under tests; follow the existing naming (e.g. `test_agent_friendliness.py`).

## 5. Minimum deliverables

Declared:
- Tests named as `test_<contract>_<behavior>` (BDD style) ([`CLAUDE.md:959`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L959))
- Each module has its own test class ([`CLAUDE.md:960`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L960))
- Security behaviors tested explicitly ([`CLAUDE.md:961`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L961))
- Edge cases tested (empty files, syntax errors, symlinks) ([`CLAUDE.md:962`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L962))
- Integration tests validate end-to-end pipeline ([`CLAUDE.md:963`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L963))
- "Classs" regression test prevents re-introduction ([`CLAUDE.md:964`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L964))
- All new modules have complete contract test suites ([`CLAUDE.md:965`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L965))
- Mutation check after SDD+TDD+BDD: introduce one-line mutants (validation bypass, escaping bypass, ordering change); a killed mutant fails at least one test, a surviving mutant requires a stronger test before refactor ([`CLAUDE.md:966`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L966))
- Property-based parser tests skip cleanly when hypothesis is not installed (inert strategy placeholders, identity decorators) ([`CLAUDE.md:967`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L967))
- English only, no emojis, no prose comments, docstrings on every public and private function ([`CLAUDE.md:970`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L970))
- DRY and SOLID, one self-contained file per contract, production code with no placeholders or simplifications ([`CLAUDE.md:971`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L971))
- No hardcoded tuneables or magic numbers: every setting lives in Config ([`CLAUDE.md:972`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L972))
- No absolute paths, no network calls from analysis or export modules, all untrusted text escaped at the boundary ([`CLAUDE.md:973`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L973))
- Boy scout: any technical debt or security flaw found during the change is fixed without losing functionality ([`CLAUDE.md:974`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/CLAUDE.md#L974))

Measured baseline:
- Tests pass: `python -m pytest -q`.
- Docstring coverage stays at or above 59%.
- No new security findings at medium or above (current: 0).
- No new dependency cycles (current: 0).
- Files stay under 300 lines where possible (`readmenator . lint`).
- Docs refreshed: `readmenator . --rebuild`, and decisions recorded in section 7.

## 6. Risks to respect

- God nodes (changes ripple widely): [`readmenator/_config.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_config.py), [`readmenator/_models.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_models.py), [`readmenator/_app.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_app.py), [`readmenator/_pipeline.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_pipeline.py), [`readmenator/parsers/__init__.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/parsers/__init__.py)
- Hotspots (complex and central): [`readmenator/_vendor/force-graph.min.js`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_vendor/force-graph.min.js), [`readmenator/_video.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_video.py), [`readmenator/_app.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_app.py), [`readmenator/_diagrams.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator/_diagrams.py), [`tests/test_parsers.py`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/tests/test_parsers.py)
- Full blast radius: [`readmenator-agent/GOTCHAS.md`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator-agent/GOTCHAS.md); findings: [`readmenator-agent/SECURITY.md`](https://github.com/grisuno/ReadMenator/blob/28025c3bbde91031be09f8a366e1e9b4785bafdd/readmenator-agent/SECURITY.md).

## 7. Session log (preserved across rebuilds)

Append with `readmenator . remember "<note>" --kind <kind> --sem "synonym, synonym"` (kinds: business, decision, rule, workflow, style, deliverable, gotcha, todo, note) or the MCP tool `readmenator.remember`. Record business rules, decisions and their reasons, workflow changes, and anything the next session must not rediscover. `--sem` seeds 3-5 synonyms at write time so `readmenator . recall` finds the note without embeddings.

<!-- readmenator:memory:notes:begin -->
- 2026-10-21 [decision] Added _receipts/_uncertainty/_hypotheses contracts: deploynator release receipts ingest (observed/candidate/predicted evidence hierarchy), uncertainty scorer (heuristic + optional sklearn RF, predictions carry model version and provenance), hypothesis validator (LLM proposals never enter graph unverified). CLI: readmenator . receipts [dir].
- 2026-10-21 [workflow] Deployment flow: deploynator release --receipt (or --trace with dry-run) writes receipt JSON at release-receipts/; readmenator . receipts consumes them writing RELEASES.md + release-edges.json (confirmed/unobserved/predicted edges). _receipts.py maps receipt commands to callership via stage labels (release:<platform> -> Platform.create_release).
- 2026-10-21 [decision] Packaged skills updated: new readmenator-receipts skill (receipt ingest + evidence reconciliation workflow); orient cheat sheet links release evidence layer; deploynator SKILL.md now documents --receipt/--trace and the receipt consumption chain.
- 2026-10-28 [decision] Video act XII (The Organism) tells the git history: readmenator/_githistory.py reads every release tag (plus first commit and HEAD) with read-only git plumbing, materialises each tracked tree with the same scanner, and the union graph grows release by release (ghosts for unborn files, heartbeat pulse per landing release, final fold onto the community globe).
<!-- readmenator:memory:notes:end -->
