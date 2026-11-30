# SRE Python Scripts

This folder contains a collection of Python scripts covering common day-to-day tasks for **Site Reliability Engineers (SREs)**. The scripts are focused on AWS infrastructure management, external API consumption, and observability/monitoring routines.

---

## Scripts

### `artifact_clean.py`
Connects to **AWS ECR** and lists images that exceed a configurable retention count, identifying candidates for deletion. Images tagged `latest` are always preserved. The actual `batch_delete_image` call is commented out: the script reports, a human deletes. Useful for controlling registry storage costs.

### `certificate.py`
Checks the **SSL certificate expiration date** for a list of domains. Prints a status report indicating how many days remain before expiry, with a critical alert threshold at 30 days.

### `garbage_collector.py`
Scans **AWS EBS volumes** in a given region and identifies those with `available` status — meaning they are not attached to any EC2 instance and are generating unnecessary cost. Outputs a list of orphaned volumes for review.

### `github_api_consumer.py`
Queries the **GitHub API** for the first page of public repositories of the HashiCorp organization and filters for Terraform-related repos. Demonstrates API consumption hygiene: a 5-second timeout, HTTP error checking via `raise_for_status()`, and a non-zero exit code so a pipeline stops instead of continuing on an empty result. Pagination is not implemented.

### `log_analyzer.py`
Parses a server log file and counts **HTTP 500 errors per IP address** with a line-by-line read (memory-efficient for large files). A small sample, `server_logs.txt`, ships with the repository.

---

## Requirements

- Python 3.8+
- `boto3` — for AWS scripts (`artifact_clean.py`, `garbage_collector.py`)
- `requests` — for API scripts (`github_api_consumer.py`)

Install dependencies with:

```bash
pip install boto3 requests
```

> **Note:** AWS scripts require valid credentials configured via `aws configure` or environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`).

---

## CI

A push or pull request runs `ruff check` (import order, unused names, syntax-adjacent errors) and
`python -m compileall` over every script. That catches the class of error that would otherwise be
found by cron at 3 a.m. — it does not test behaviour, because none of these scripts has tests yet.
The rules live in `pyproject.toml`; the pinned linter in `requirements-dev.txt`.

## Architecture decisions

Why the destructive AWS calls are report-only by default, why every HTTP call has an explicit
timeout, and why a scripts repo needs CI at all: [`docs/adr/`](docs/adr/).

## License

MIT — see [LICENSE](LICENSE).
