# Project evidence index

This folder is the curated entry point for project evidence. Source copies remain
in `services_ss/` and `evaluation/nist_csf/evidence/`; the files listed here are
copies with clearer names. The screenshots are evidence from particular dates and
should not be presented as live system state.

## Evidence available

| File | What it shows | Caveat |
|---|---|---|
| `03-answer-with-citations.json` | Earlier successful API answer with source metadata | Historical functional example, not part of the NIST metric calculation |
| `04-abstention-check.json` | Earlier unanswerable-question response | One example does not establish a rate |
| `synthetic-baseline-metrics.png` | Earlier synthetic-corpus baseline score | Keep separate from NIST results |
| `current-services-six.png` | Compose output showing all six services running | Snapshot only; verify `docker compose ps` for current status |
| `github-actions-ci-passing.png` | GitHub Actions `test` job succeeded; Ruff passed and pytest reported 9 passed | Snapshot includes non-failing Ruff `noqa` and pytest-asyncio deprecation warnings |
| `historical-service-state-4-containers.png` | Older Compose output | Shows API, Chroma, Ollama, and PostgreSQL only; it does not prove all six services were running |
| [`nist_csf/baseline-final-review-56.png`](./nist_csf/baseline-final-review-56.png) | NIST baseline score after all 56 answers were reviewed | The actual JSON score files remain authoritative |
| [`nist_csf/baseline-partial-review-33.png`](./nist_csf/baseline-partial-review-33.png) | Earlier partial NIST baseline score | Superseded; only 33 answers were reviewed at that point |
| [`nist_csf/grafana-dashboard-upper.png`](./nist_csf/grafana-dashboard-upper.png) | Upper Grafana panels: requests, errors, latency, and time to first token | One of two captures; dashboard sections were captured separately |
| [`nist_csf/grafana-dashboard-lower.png`](./nist_csf/grafana-dashboard-lower.png) | Lower Grafana panels: latency, time to first token, and ingestion failures | Complements the upper capture; same one-hour dashboard view |
| [`nist_csf/prometheus-target.png`](./nist_csf/prometheus-target.png) | Prometheus `docenquire` scrape target is UP | Snapshot only; target state can change |
| [`nist_csf/health_check.png`](./nist_csf/health_check.png) | Internal API health check during the no-egress test; shows 3,502 chunks and one collection | Pair with the external-request result in `no-egress-smoke-test.png` |
| [`nist_csf/no-egress-smoke-test.png`](./nist_csf/no-egress-smoke-test.png) | External HTTPS request fails with DNS resolution error inside the no-egress API container | Complements `health_check.png`; captures are split across two screenshots |

## Evidence still to capture

- A prompt-v2 console score screenshot, if a visual score artifact is desired.

Do not label missing evidence as completed. For evaluation numbers, use the
machine-readable reviewed files under `evaluation/nist_csf/` and the report in
that folder rather than screenshots of terminal output.
