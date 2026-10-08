# orphans

*Community 5 | 2 files | cohesion 0.00*

## Definition

This community groups 2 file(s) rooted at `tests` with dominant language py (cohesion 0.00). Central symbols: `Config`, `GitHubClient`, `Orchestrator`, `RepositoryProcessor`, `TestOrchestrator`, `__init__`, `_build_readmenator_command`, `_cleanup_temp_dir`. Core file: [`readmenator_orchestrator.py`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py) (37 symbols).

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`readmenator_orchestrator.py`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py) | py | utility | 37 | no |
| [`tests/__init__.py`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/tests/__init__.py) | py | testing | 0 | no |

## Key Symbols

- `Config` (class, [`readmenator_orchestrator.py:21`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L21)) `class Config`
- `_validate_repo_name` (method, [`readmenator_orchestrator.py:56`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L56)) `def _validate_repo_name(name)`
- `_validate_branch_name` (method, [`readmenator_orchestrator.py:62`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L62)) `def _validate_branch_name(name)`
- `_safe_env` (method, [`readmenator_orchestrator.py:68`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L68)) `def _safe_env()`
- `GitHubClient` (class, [`readmenator_orchestrator.py:83`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L83)) `class GitHubClient`
- `__init__` (method, [`readmenator_orchestrator.py:84`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L84)) `def __init__(self, config)`
- `_resolve_user` (method, [`readmenator_orchestrator.py:89`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L89)) `def _resolve_user(self)`
- `_setup_git_auth` (method, [`readmenator_orchestrator.py:110`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L110)) `def _setup_git_auth(self)`
- `list_repos` (method, [`readmenator_orchestrator.py:124`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L124)) `def list_repos(self)`
- `close_existing_prs` (method, [`readmenator_orchestrator.py:136`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L136)) `def close_existing_prs(self, repo)`
- `delete_remote_branch` (method, [`readmenator_orchestrator.py:164`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L164)) `def delete_remote_branch(self, repo)`
- `create_pr` (method, [`readmenator_orchestrator.py:176`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L176)) `def create_pr(self, repo, default_branch, timestamp)`
- `RepositoryProcessor` (class, [`readmenator_orchestrator.py:197`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L197)) `class RepositoryProcessor`
- `__init__` (method, [`readmenator_orchestrator.py:198`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L198)) `def __init__(self, config, github_client)`
- `process` (method, [`readmenator_orchestrator.py:202`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L202)) `def process(self, repo)`
- `_get_default_branch` (method, [`readmenator_orchestrator.py:231`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L231)) `def _get_default_branch(self, repo)`
- `_clone_repository` (method, [`readmenator_orchestrator.py:247`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L247)) `def _clone_repository(self, repo)`
- `_run_readmenator` (method, [`readmenator_orchestrator.py:263`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L263)) `def _run_readmenator(self, repo_dir)`
- `_build_readmenator_command` (method, [`readmenator_orchestrator.py:283`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L283)) `def _build_readmenator_command(self, repo_dir)` - Return the full rebuild command with all improvements enabled.
- `_copy_to_docs_dir` (method, [`readmenator_orchestrator.py:293`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L293)) `def _copy_to_docs_dir(self, repo_dir, generated_file)`
- `_commit_and_push` (method, [`readmenator_orchestrator.py:313`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L313)) `def _commit_and_push(self, repo_dir, repo)`
- `_cleanup_temp_dir` (method, [`readmenator_orchestrator.py:361`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L361)) `def _cleanup_temp_dir(temp_dir)`
- `Orchestrator` (class, [`readmenator_orchestrator.py:366`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L366)) `class Orchestrator`
- `__init__` (method, [`readmenator_orchestrator.py:367`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L367)) `def __init__(self, config)`
- `run` (method, [`readmenator_orchestrator.py:372`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L372)) `def run(self, dry_run, only_repo)`
- `TestOrchestrator` (class, [`readmenator_orchestrator.py:421`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L421)) `class TestOrchestrator(TestCase)`
- `setUp` (method, [`readmenator_orchestrator.py:422`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L422)) `def setUp(self)`
- `tearDown` (method, [`readmenator_orchestrator.py:426`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L426)) `def tearDown(self)`
- `test_config_immutability` (method, [`readmenator_orchestrator.py:429`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L429)) `def test_config_immutability(self)`
- `test_config_defaults` (method, [`readmenator_orchestrator.py:433`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py#L433)) `def test_config_defaults(self)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 0
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- [INFERRED] shares_context community 0 <-> 5 (strength 0.5): Inferred shared context (language py and layer utility) with no import path between community 0 (readmenator: _pipeline) and community 5 (orphans).
- [INFERRED] shares_context community 1 <-> 5 (strength 0.5): Inferred shared context (language py and layer utility) with no import path between community 1 (readmenator/parsers) and community 5 (orphans).
- [INFERRED] shares_context community 2 <-> 5 (strength 0.5): Inferred shared context (language py and layer utility) with no import path between community 2 (readmenator: _diagrams) and community 5 (orphans).
- [INFERRED] shares_context community 3 <-> 5 (strength 0.5): Inferred shared context (language py and layer utility) with no import path between community 3 (readmenator: _agent_output) and community 5 (orphans).
- [INFERRED] shares_context community 4 <-> 5 (strength 0.5): Inferred shared context (language py) with no import path between community 4 (readmenator: _agent_injector) and community 5 (orphans).

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- Why do 2 file(s) lack file-level docs (e.g. [`readmenator_orchestrator.py`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py))? What purpose do they serve?
- What would break if the most connected file in orphans changed?
- Should orphans be split, given cohesion 0.00?

## Sources

- [`readmenator_orchestrator.py`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/readmenator_orchestrator.py)
- [`tests/__init__.py`](https://github.com/grisuno/ReadMenator/blob/1e0fd0b09c71d3b2bb14bc7fa7336096e4ba1a13/tests/__init__.py)
