## Cursor Cloud specific instructions

This is **OpenAI Evals**, a Python framework for evaluating LLMs. See `README.md` for full docs.

### Activating the environment

```sh
source /workspace/.venv/bin/activate
```

All commands below assume the venv is active.

### Running tests

Unit tests require `OPENAI_API_KEY` to be set (even a dummy value works for non-API tests, since `evals/__init__.py` initialises an OpenAI client at import time):

```sh
OPENAI_API_KEY=sk-dummy pytest tests/ -v
```

Additional test files live alongside eval suites (e.g. `evals/elsuite/bluff/bluff/test_bluff_game.py`).

### Linting

- **mypy**: `mypy --config-file=mypy.ini --no-site-packages .` (2 pre-existing errors in the repo)
- **ruff**: The `pyproject.toml` sets `line-length = 767` which exceeds the max (320) supported by ruff >= 0.1. The pre-commit config pins ruff `v0.0.277` which supported this. To run ruff locally, either use `pre-commit run ruff` or lower `line-length` temporarily.
- **black**: `black --check --line-length=100 .`
- **isort**: `isort --check --line-length=100 --profile=black .`

### Running evals (requires a real `OPENAI_API_KEY`)

```sh
oaieval gpt-3.5-turbo test-match
```

See `docs/run-evals.md` for full CLI reference.

### Key caveats

- Importing `evals` triggers OpenAI client instantiation, so `OPENAI_API_KEY` must be set (even a dummy value) before any import or CLI use.
- Git-LFS is needed for eval dataset `.jsonl` files under `evals/registry/data/`. Run `git lfs pull` to hydrate them.
- The `multistep_web_tasks` eval suite requires Docker and ~200 GB of WebArena container images; skip it for normal development.
