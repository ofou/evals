# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is the **OpenAI Evals** framework — a Python library and CLI for evaluating LLMs. The core CLI commands are `oaieval` (single eval) and `oaievalset` (eval set). See `README.md` and `docs/run-evals.md` for usage.

### Environment

- Python 3.12, virtual environment at `.venv` (activate with `source .venv/bin/activate`).
- Package installed in editable mode (`pip install -e ".[formatters]"`).
- Git LFS is required — eval datasets under `evals/registry/data/` are LFS-tracked.
- `OPENAI_API_KEY` env var is **required** at import time (module-level `OpenAI()` client in `evals/registry.py`). For unit tests that don't call the API, set `OPENAI_API_KEY=sk-test-dummy`.

### Running tests

```sh
source .venv/bin/activate
OPENAI_API_KEY=sk-test-dummy python -m pytest tests/ evals/elsuite/basic/ evals/data_test.py evals/registry_test.py evals/record_test.py -v
```

Most test files follow the `*_test.py` naming pattern. Unit tests do not require a real API key.

### Linting

- **mypy**: `mypy --config-file=mypy.ini --no-site-packages .` (2 pre-existing errors in repo)
- **black**: `black --check --line-length=100 .`
- **isort**: `isort --check --line-length=100 --profile=black .`
- **ruff**: The `pyproject.toml` sets `line-length = 767` which exceeds the max (320) in modern ruff versions. Use `ruff check --isolated --line-length=320 .` as a workaround, or pin ruff to `v0.0.277` per `.pre-commit-config.yaml`.

### Running evals

```sh
source .venv/bin/activate
oaieval gpt-3.5-turbo test-fuzzy-match --max_samples 5
```

Requires a valid `OPENAI_API_KEY`. Optional provider keys: `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `TOGETHER_API_KEY`.
