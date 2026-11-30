# 0001. Small plain scripts over a shared framework

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

The repository contains five top-level Python files, roughly 160 lines in total, with no package: no `setup.py`, no `pyproject.toml`, no `__init__.py`, no shared module, and no `requirements.txt`. Dependencies are `boto3` for `artifact_clean.py` and `garbage_collector.py`, `requests` for `github_api_consumer.py`, and the standard library for `certificate.py` and `log_analyzer.py`.

There is also no argument parser. Inputs are function defaults (`region='us-east-2'`, `keep_count=5`, `port=443`) or module-level constants (`url`, `file_path`, `domains_to_monitor`, `REPO_NAME`). Two scripts execute at import without a `main()` function; three define a function and call it under an `if __name__ == '__main__'` guard.

## Decision

Keep one self-contained script per operational task, depending only on `boto3`, `requests`, and the standard library. Do not introduce a CLI framework or a shared internal package yet.

## Consequences

### Positive

- Each file can be read, copied, and run on its own, which suits ad-hoc SRE work on a jump host.
- There is no install step and no import path to configure; the stdlib scripts run with a bare interpreter.
- A failure in one task cannot break another; the blast radius is the file being edited.
- Reviewing a change means reading one file, not a package plus its entry points.

### Negative

- Conventions are duplicated: boto3 client construction with a region default, error printing, and the choice between raising and exiting appear independently in each script.
- There is no shared argument handling today, so adding flags means repeating `argparse` setup in every file.
- Two scripts run at import and hard-code their input path, so they cannot be imported or tested without side effects.
- No packaging, no pinned dependency set, and no versioned release; the README documents `pip install boto3 requests` without versions.
- Interfaces are inconsistent: some scripts expose functions, others only a module-level body.

### Neutral

- The scripts assume AWS credentials are already present in the environment or profile, and do not manage them.

## Alternatives considered

- **A shared package with subcommands.** Removes duplication and gives one installable command, but adds packaging, versioning, and entry-point work disproportionate to five short scripts with no shared domain logic.
- **A CLI framework such as Click or Typer.** Better help output and argument validation, but a third dependency for scripts that currently take no arguments at all.
- **Ansible playbooks or SSM documents.** Declarative and auditable, but a much larger runtime than a single Python file for one API call.

## References

- `artifact_clean.py`
- `certificate.py`
- `garbage_collector.py`
- `github_api_consumer.py`
- `log_analyzer.py`
- `README.md`
