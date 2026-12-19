# Lowdown Scanner Report: MCP Registry reachability observations

- **Data as of:** 2026-12-19 02:09 UTC (2026-12-19 11:09 KST), the end of the most recent Scanner run
- **Report generated:** 2026-12-19 02:29 UTC
- **Observation period:** 2026-10-06 to 2026-12-19 (UTC)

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
| Cohort entries with at least one observation row in this run | 9,805 |
| Cohort entries with no observation row in this run | 195 |
| Entries of the earlier cohort `2026-10-07-v1` with at least one observation row (of 2,000) | 1,940 |
| Observation rows in this run (an entry with several remotes has several rows) | 9,967 |
| Rows where the Scanner did not call the URL (blocked by its safety checks) | 1 |
| Probe attempts (observation rows minus rows not called) | 9,966 |

## Reach level of probe attempts

| reached_level | Meaning | Count (of 9,966 probe attempts) |
|---|---|---|
| 2 | initialize and tools/list completed | 5,401 |
| 1 | initialize completed; tools/list did not | 46 |
| 0 | initialize did not complete | 4,519 |

## HTTP status of probe attempts

| HTTP status | Count (of 9,966) |
|---|---|
| 200 | 5,434 |
| 401 | 3,038 |
| no HTTP response | 513 |
| 404 | 324 |
| 302 | 168 |
| 503 | 104 |
| 502 | 60 |
| 402 | 47 |
| 301 | 32 |
| 405 | 28 |
| 410 | 28 |
| 500 | 28 |
| 308 | 27 |
| 403 | 27 |
| 400 | 26 |
| 530 | 23 |
| 429 | 21 |
| 307 | 18 |
| 525 | 5 |
| 421 | 4 |
| 523 | 4 |
| 526 | 4 |
| 201 | 1 |
| 451 | 1 |
| 522 | 1 |

## Error types of probe attempts

| error_type | Count (of 9,966) |
|---|---|
| none | 9,431 |
| dns | 283 |
| timeout | 125 |
| tls | 81 |
| invalid_response | 16 |
| conn_reset | 15 |
| conn_refused | 14 |
| network_error | 1 |

## Hosts of probe attempts

A host is the hostname of a remote URL. Several entries can share one host, and one operator can use several hosts, so host counts are not operator counts. Host names are not listed.

| Measure | Value |
|---|---|
| Distinct hosts among probe attempts | 9,101 |
| Distinct hosts with at least one reached_level 2 row | 4,795 |
| Share of probe attempts on the most frequent host | 2.1% |
| Share of probe attempts on the three most frequent hosts | 4.3% |

## Last 7 runs

Totals change when the cohort changes. To compare across the change, use the `2026-10-07-v1` columns, which count only entries of the earlier cohort.

| Run date (UTC) | Cohort | Observation rows | Entries with a row | Rows with reached_level 2 | `2026-10-07-v1` entries with a row | `2026-10-07-v1` rows with reached_level 2 |
|---|---|---|---|---|---|---|
| 2026-12-13 | `2026-10-29-v3` | 9,981 | 9,822 | 5,446 | 1,944 | 1,197 |
| 2026-12-14 | `2026-10-29-v3` | 9,979 | 9,820 | 5,433 | 1,944 | 1,198 |
| 2026-12-15 | `2026-10-29-v3` | 9,974 | 9,814 | 5,430 | 1,941 | 1,193 |
| 2026-12-16 | `2026-10-29-v3` | 9,977 | 9,815 | 5,422 | 1,941 | 1,190 |
| 2026-12-17 | `2026-10-29-v3` | 9,975 | 9,813 | 5,418 | 1,941 | 1,196 |
| 2026-12-18 | `2026-10-29-v3` | 9,974 | 9,812 | 5,408 | 1,941 | 1,193 |
| 2026-12-19 | `2026-10-29-v3` | 9,967 | 9,805 | 5,401 | 1,940 | 1,189 |

## Data

Raw per-observation records are exported weekly as CSV in `scanner_observations/` in this repository. This report is regenerated from the database after each daily run.
