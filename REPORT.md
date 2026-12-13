# Lowdown Scanner Report: MCP Registry reachability observations

- **Data as of:** 2026-12-13 02:08 UTC (2026-12-13 11:08 KST), the end of the most recent Scanner run
- **Report generated:** 2026-12-13 02:24 UTC
- **Observation period:** 2026-10-06 to 2026-12-13 (UTC)

Lowdown Scanner observes 10,000 MCP Registry entries every day and records MCP initialize and tools/list reachability, HTTP status, latency, and tool-count changes. This report summarizes the most recent run. The 10,000 entries are a fixed sample (cohort `2026-10-29-v3`): all 2,000 entries of the earlier cohort `2026-10-07-v1` plus 8,000 entries added when the sample was extended, selected from the official MCP Registry with a per-host limit (rules in the README) and unchanged since. They are Registry entries, not operators, and they do not represent the whole Registry.

## Scope and limits

- The Scanner sends `initialize` and `tools/list` only. It never calls a tool and does not authenticate. A `401` or `403` is recorded as the HTTP status that was observed; it is not classified as success or failure.
- The Scanner does not follow redirects; a `3xx` status is recorded as the response received from the original URL.
- Each entry is observed once per day from a single network location (GitHub Actions). These counts describe single probes, not availability or uptime.
- `reached_level 2` means the probe completed `initialize` and `tools/list` at that moment. It does not mean a tool executed successfully.
- Cohort entries with no observation row in a run are counted separately and are not recorded as failures.
- This report contains no scores, rankings, labels, or individual server names.

## Latest run

| Measure | Count |
|---|---|
| Cohort entries (fixed sample, `2026-10-29-v3`) | 10,000 |
| Cohort entries with at least one observation row in this run | 9,822 |
| Cohort entries with no observation row in this run | 178 |
| Entries of the earlier cohort `2026-10-07-v1` with at least one observation row (of 2,000) | 1,944 |
| Observation rows in this run (an entry with several remotes has several rows) | 9,981 |
| Rows where the Scanner did not call the URL (blocked by its safety checks) | 2 |
| Probe attempts (observation rows minus rows not called) | 9,979 |

## Reach level of probe attempts

| reached_level | Meaning | Count (of 9,979 probe attempts) |
|---|---|---|
| 2 | initialize and tools/list completed | 5,446 |
| 1 | initialize completed; tools/list did not | 50 |
| 0 | initialize did not complete | 4,483 |

## HTTP status of probe attempts

| HTTP status | Count (of 9,979) |
|---|---|
| 200 | 5,479 |
| 401 | 3,074 |
| no HTTP response | 457 |
| 404 | 332 |
| 302 | 168 |
| 503 | 91 |
| 502 | 55 |
| 402 | 46 |
| 301 | 34 |
| 403 | 29 |
| 308 | 28 |
| 400 | 27 |
| 500 | 27 |
| 405 | 26 |
| 530 | 26 |
| 410 | 25 |
| 429 | 20 |
| 307 | 18 |
| 525 | 5 |
| 421 | 4 |
| 526 | 4 |
| 201 | 1 |
| 451 | 1 |
| 522 | 1 |
| 523 | 1 |

## Error types of probe attempts

| error_type | Count (of 9,979) |
|---|---|
| none | 9,501 |
| dns | 253 |
| timeout | 111 |
| tls | 71 |
| invalid_response | 16 |
| conn_reset | 14 |
| conn_refused | 12 |
| network_error | 1 |

## Hosts of probe attempts

A host is the hostname of a remote URL. Several entries can share one host, and one operator can use several hosts, so host counts are not operator counts. Host names are not listed.

| Measure | Value |
|---|---|
| Distinct hosts among probe attempts | 9,112 |
| Distinct hosts with at least one reached_level 2 row | 4,831 |
| Share of probe attempts on the most frequent host | 2.1% |
| Share of probe attempts on the three most frequent hosts | 4.3% |

## Last 7 runs

Totals change when the cohort changes. To compare across the change, use the `2026-10-07-v1` columns, which count only entries of the earlier cohort.

| Run date (UTC) | Cohort | Observation rows | Entries with a row | Rows with reached_level 2 | `2026-10-07-v1` entries with a row | `2026-10-07-v1` rows with reached_level 2 |
|---|---|---|---|---|---|---|
| 2026-12-07 | `2026-10-29-v3` | 10,000 | 9,843 | 5,480 | 1,948 | 1,206 |
| 2026-12-08 | `2026-10-29-v3` | 9,993 | 9,836 | 5,469 | 1,946 | 1,204 |
| 2026-12-09 | `2026-10-29-v3` | 9,987 | 9,832 | 5,488 | 1,945 | 1,203 |
| 2026-12-10 | `2026-10-29-v3` | 9,985 | 9,830 | 5,460 | 1,944 | 1,201 |
| 2026-12-11 | `2026-10-29-v3` | 9,987 | 9,827 | 5,397 | 1,944 | 1,189 |
| 2026-12-12 | `2026-10-29-v3` | 9,984 | 9,825 | 5,452 | 1,944 | 1,193 |
| 2026-12-13 | `2026-10-29-v3` | 9,981 | 9,822 | 5,446 | 1,944 | 1,197 |

## Data

Raw per-observation records are exported weekly as CSV in `scanner_observations/` in this repository. This report is regenerated from the database after each daily run.
