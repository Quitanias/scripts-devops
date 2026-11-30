# Architecture Decision Records

This directory records the decisions behind a small collection of SRE scripts: why each task stays a standalone file instead of a framework, why the cost scripts report rather than delete, why network calls time out and fail loudly, why certificate expiry uses the standard library, and what a minimal CI gate can and cannot prove.

The records describe the repository as it is, including the scripts that do not yet follow the convention they are named after. Statuses are as of 2026-11-28. Superseding a decision means adding a new record rather than rewriting an accepted one.

| Number | Title | Status |
|---|---|---|
| 0001 | Small plain scripts over a shared framework | Accepted |
| 0002 | Report by default, never delete automatically | Accepted |
| 0003 | Explicit timeouts and fail loudly | Accepted |
| 0004 | Stdlib SSL for certificate expiry monitoring | Accepted |
| 0005 | A minimal CI gate: ruff and compileall | Accepted |
