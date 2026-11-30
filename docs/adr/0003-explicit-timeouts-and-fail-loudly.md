# 0003. Explicit timeouts and fail loudly

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

`github_api_consumer.py` is the reference implementation of the convention: `requests.get(url, timeout=5)`, then `response.raise_for_status()`, wrapped in `except requests.exceptions.RequestException`, which prints a `[CRITICAL]` line and calls `sys.exit(1)` so that a pipeline invoking the script stops.

`certificate.py` applies part of the convention: `socket.create_connection((hostname, port), timeout=10)` bounds the TLS handshake, but a failure is returned as `(None, error)` and the main block prints `ERROR` while still exiting 0. `artifact_clean.py` catches `Exception`, prints it, and exits 0. `garbage_collector.py` has no error handling. `log_analyzer.py` catches `FileNotFoundError`, prints a message, and exits 0.

## Decision

Every network call carries an explicit timeout, HTTP error statuses are raised rather than inspected, and an unrecoverable failure exits non-zero. A script that cannot do its job must fail the process, not print and continue.

## Consequences

### Positive

- A hung endpoint cannot hold a job open until the runner's own timeout; the failure arrives in seconds.
- A 4xx or 5xx response is treated as an error instead of being parsed as if it were data.
- A non-zero exit is visible to cron, a shell `&&` chain, or a CI step, which is the only signal those systems reliably read.
- The log line names the failure and the endpoint, so the operator does not have to reproduce it to learn what happened.

### Negative

- The convention is not applied repo-wide yet: three scripts still swallow errors and return 0, so a green run can mean "did nothing".
- `certificate.py` cannot distinguish "all certificates healthy" from "every check failed" by exit code.
- There is no retry or backoff, so a transient DNS or TLS failure fails the run immediately.
- Failures and reports both go to stdout, so a consumer cannot separate diagnostics from data without parsing prefixes.

### Neutral

- Five seconds for the GitHub API and ten seconds for a TLS handshake are judgement calls, not measured values.

## Alternatives considered

- **Retry with exponential backoff.** Handles transient failures, but hides persistent ones unless the final failure still exits non-zero, and adds a dependency or custom loop.
- **Let exceptions propagate uncaught.** Simplest way to get a non-zero exit and a traceback, at the cost of a readable message and a controlled exit code.
- **The `logging` module with structured exit codes.** Better for aggregation, but a larger change than the scripts currently warrant.

## References

- `github_api_consumer.py`
- `certificate.py`
- `artifact_clean.py`
- `garbage_collector.py`
- `log_analyzer.py`
