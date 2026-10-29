# API (page 3 of 3)
Previous: [API_p2.md](Agent-API_p2)

## readmenator_orchestrator.py
- `GitHubClient.__init__` (method) [`readmenator_orchestrator.py:84`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L84) `def __init__(self, config)`
- `GitHubClient.list_repos` (method) [`readmenator_orchestrator.py:124`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L124) `def list_repos(self)`
- `GitHubClient.close_existing_prs` (method) [`readmenator_orchestrator.py:136`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L136) `def close_existing_prs(self, repo)`
- `GitHubClient.delete_remote_branch` (method) [`readmenator_orchestrator.py:164`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L164) `def delete_remote_branch(self, repo)`
- `GitHubClient.create_pr` (method) [`readmenator_orchestrator.py:176`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L176) `def create_pr(self, repo, default_branch, timestamp)`
- `RepositoryProcessor.__init__` (method) [`readmenator_orchestrator.py:198`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L198) `def __init__(self, config, github_client)`
- `RepositoryProcessor.process` (method) [`readmenator_orchestrator.py:202`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L202) `def process(self, repo)`
- `Orchestrator.__init__` (method) [`readmenator_orchestrator.py:367`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L367) `def __init__(self, config)`
- `Orchestrator.run` (method) [`readmenator_orchestrator.py:372`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L372) `def run(self, dry_run, only_repo)`
- `TestOrchestrator.setUp` (method) [`readmenator_orchestrator.py:422`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L422) `def setUp(self)`
- `TestOrchestrator.tearDown` (method) [`readmenator_orchestrator.py:426`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L426) `def tearDown(self)`
- `TestOrchestrator.test_config_immutability` (method) [`readmenator_orchestrator.py:429`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L429) `def test_config_immutability(self)`
- `TestOrchestrator.test_config_defaults` (method) [`readmenator_orchestrator.py:433`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L433) `def test_config_defaults(self)`
- `TestOrchestrator.test_rebuild_command_includes_full_concept_layer` (method) [`readmenator_orchestrator.py:441`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L441) `def test_rebuild_command_includes_full_concept_layer(self)` -- The orchestrator must force a full rebuild with all improvements.
- `TestOrchestrator.test_pr_body_mentions_concept_layer` (method) [`readmenator_orchestrator.py:452`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L452) `def test_pr_body_mentions_concept_layer(self)`
- `TestOrchestrator.test_skip_repos_logic` (method) [`readmenator_orchestrator.py:458`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L458) `def test_skip_repos_logic(self)`
- `TestOrchestrator.test_repo_name_validation` (method) [`readmenator_orchestrator.py:462`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L462) `def test_repo_name_validation(self)`
- `TestOrchestrator.test_branch_name_validation` (method) [`readmenator_orchestrator.py:472`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L472) `def test_branch_name_validation(self)`
- `parse_arguments` (function) [`readmenator_orchestrator.py:481`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L481) `def parse_arguments()`
- `main` (function) [`readmenator_orchestrator.py:498`](https://github.com/grisuno/ReadMenator/blob/36f3485baecf748d2b60cfc4a8710b7ebcf84b02/readmenator_orchestrator.py#L498) `def main()`

