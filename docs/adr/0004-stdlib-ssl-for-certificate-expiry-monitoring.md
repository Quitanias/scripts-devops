# 0004. Stdlib SSL for certificate expiry monitoring

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

`certificate.py` checks certificate expiry for the three domains in `domains_to_monitor`. It builds an `ssl.create_default_context()`, opens `socket.create_connection((hostname, port), timeout=10)`, wraps the socket with `server_hostname=hostname` so SNI is sent, reads `getpeercert()`, and parses `notAfter` with `strptime(..., '%b %d %H:%M:%S %Y %Z')`. Days remaining are `expire_date - utcnow()`, and the report marks a domain `CRITICAL` below 30 days, `OK` otherwise, and `ERROR` when the check raises.

Because `create_default_context()` verifies the chain and hostname during the handshake, an untrusted or expired chain fails the wrap and lands in the `ERROR` branch rather than producing a day count.

## Decision

Use the standard library's `ssl` and `socket` modules, with no SaaS dependency and no external package, and treat 30 days as the warning threshold.

## Consequences

### Positive

- No dependency to install, no API key, and no account; the script runs anywhere a Python interpreter exists.
- No domain or certificate data leaves the host, which keeps an internal inventory private.
- SNI is set explicitly, so the check works for hosts that share an IP address.
- A ten-second socket timeout bounds each domain, so a blackholed host cannot stall the whole run indefinitely.

### Negative

- Only the leaf certificate's `notAfter` is read; the script does not report separate expiry dates for intermediates or roots, and has no chain policy of its own beyond the default verification context.
- No revocation check (OCSP or CRL) is performed.
- No alerting integration: a `CRITICAL` line is printed and the process still exits 0, so nothing pages, files a ticket, or fails a pipeline.
- Checks are sequential, one connection per domain, with a fixed port of 443.
- `%Z` parsing depends on the platform's C library accepting the certificate's `GMT` suffix, which is fine on Linux but not guaranteed everywhere.

### Neutral

- The 30-day threshold is a static constant in the main block, not configurable per domain.

## Alternatives considered

- **A SaaS certificate-monitoring service.** Gives history, chain detail, and alert routing out of the box, but adds a vendor, an account, and outbound disclosure of the monitored hostnames.
- **`prometheus/blackbox_exporter` with `probe_ssl_earliest_cert_expiry`.** Already the right shape for alerting and would reuse the monitoring stack, but it moves the check out of the script collection and requires a running Prometheus.
- **Parsing `openssl s_client` output.** No Python TLS code to maintain, but adds an external binary and brittle text parsing.

## References

- `certificate.py`
- `README.md`
