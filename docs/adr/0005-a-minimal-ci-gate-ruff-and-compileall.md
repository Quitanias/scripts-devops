# 0005. A minimal CI gate: ruff and compileall

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

The repository had no CI: no `.github/workflows`, no linter configuration, no tests, and no `.gitignore`, so any tool that writes `__pycache__` polluted `git status`. This ADR records the change that adds the gate, the linter configuration and the ignore file.

The scripts are five standalone files with top-level side effects. Two of them do all their work at import time, which means a test suite cannot import them without executing network or filesystem calls. There is no refactored boundary between input, parsing, and output to test yet.

## Decision

Add one CI job that runs on push and pull request and does two things: `ruff check .` for lint, and a byte-compile pass (`python -m compileall -q .`) for syntax. No behavioural tests are claimed by this gate. The rule selection (`E`, `F`, `W`, `I`), the target Python version and the line length live in `pyproject.toml`; the linter version is pinned in `requirements-dev.txt`, so a new ruff release cannot turn a green branch red on its own.

## Consequences

### Positive

- Syntax errors in any file, including files that are never imported, fail before merge.
- Ruff's default pyflakes rules catch undefined names, unused imports, and several f-string mistakes, which are the most common breakage in copy-edited scripts.
- The gate needs no AWS credentials, no GitHub token, and no network access to third-party APIs, so it is fast and safe on pull requests from forks.
- It establishes a CI entry point that behavioural tests and type checks can be added to later.

### Negative

- A green run says the code compiles and lints; it does not say the script works.
- Nothing verifies boto3 call shapes, IAM permissions, parsing logic, exit codes, or the accuracy of the README.
- The pin has a cost: upgrading ruff is a deliberate commit that may surface new violations, rather than a change that happens by itself on a runner.
- `compileall` writes `__pycache__` into the working tree; the new `.gitignore` covers it, but the job could set `PYTHONDONTWRITEBYTECODE` instead.
- A workflow file alone changes nothing without branch protection requiring the check.

### Neutral

- Ruff is a single fast binary; there is no matrix and no dependency on a specific Python patch version beyond the one the runner provides.

## Honest follow-up

Behavioural coverage needs the parsing logic extracted into pure functions and then tested with pytest:

- `log_analyzer.py`: a function that takes lines and returns 500 counts per IP. The script used to open `./server_logs.txt` while the repository shipped `logs_servidor.txt` wrapped in a Python string assignment, so it raised `FileNotFoundError` as committed; the sample is now `server_logs.txt` with raw lines, but the path is still hardcoded and untested.
- `artifact_clean.py`: a function that selects image digests to delete given a list and `keep_count`, so the `latest` protection and the off-by-one boundary can be asserted.
- `certificate.py`: a function that computes days remaining from a `notAfter` string and a fixed `now`, so the 30-day boundary is deterministic instead of dependent on the current date.

Until those extractions exist, the CI gate should not be described as testing the scripts.

## Alternatives considered

- **Pytest only, with no lint.** Closer to real coverage, but there is nothing importable to test yet, so the gate would pass vacuously.
- **Pre-commit hooks.** Catches the same issues earlier, but is local, opt-out, and does not gate a pull request by itself.
- **Mypy or pyright.** Valuable once the boto3 response shapes are annotated, but the scripts have no type hints and the initial noise would be large.

## References

- `README.md`
- `log_analyzer.py`
- `artifact_clean.py`
- `certificate.py`
- `logs_servidor.txt`
