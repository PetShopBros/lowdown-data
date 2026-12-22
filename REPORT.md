# Lowdown Scanner Report: MCP Registry reachability observations

- **Data as of:** 2026-12-22 02:10 UTC (2026-12-22 11:10 KST), the end of the most recent Scanner run
- **Report generated:** 2026-12-22 02:35 UTC
- **Observation period:** 2026-10-06 to 2026-12-22 (UTC)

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
| Cohort entries with at least one observation row in this run | 9,795 |
| Cohort entries with no observation row in this run | 205 |
| Entries of the earlier cohort `2026-10-07-v1` with at least one observation row (of 2,000) | 1,937 |
| Observation rows in this run (an entry with several remotes has several rows) | 9,955 |
| Rows where the Scanner did not call the URL (blocked by its safety checks) | 1 |
| Probe attempts (observation rows minus rows not called) | 9,954 |

## Reach level of probe attempts

| reached_level | Meaning | Count (of 9,954 probe attempts) |
|---|---|---|
| 2 | initialize and tools/list completed | 5,300 |
| 1 | initialize completed; tools/list did not | 46 |
| 0 | initialize did not complete | 4,608 |

## HTTP status of probe attempts

| HTTP status | Count (of 9,954) |
|---|---|
| 200 | 5,334 |
| 401 | 3,005 |
| no HTTP response | 604 |
| 404 | 321 |
| 302 | 168 |
| 503 | 116 |
| 403 | 58 |
| 502 | 52 |
| 402 | 44 |
| 301 | 31 |
| 500 | 31 |
| 405 | 28 |
| 410 | 27 |
| 308 | 26 |
| 400 | 26 |
| 429 | 23 |
| 530 | 22 |
| 307 | 18 |
| 525 | 5 |
| 421 | 4 |
| 526 | 4 |
| 202 | 2 |
| 201 | 1 |
| 406 | 1 |
| 451 | 1 |
| 522 | 1 |
| 523 | 1 |

## Error types of probe attempts

| error_type | Count (of 9,954) |
|---|---|
| none | 9,327 |
| dns | 295 |
| timeout | 202 |
| tls | 76 |
| invalid_response | 21 |
| conn_reset | 18 |
| conn_refused | 14 |
| network_error | 1 |

## Hosts of probe attempts

A host is the hostname of a remote URL. Several entries can share one host, and one operator can use several hosts, so host counts are not operator counts. Host names are not listed.

| Measure | Value |
|---|---|
| Distinct hosts among probe attempts | 9,091 |
| Distinct hosts with at least one reached_level 2 row | 4,700 |
| Share of probe attempts on the most frequent host | 2.1% |
| Share of probe attempts on the three most frequent hosts | 4.3% |

## Last 7 runs

Totals change when the cohort changes. To compare across the change, use the `2026-10-07-v1` columns, which count only entries of the earlier cohort.

| Run date (UTC) | Cohort | Observation rows | Entries with a row | Rows with reached_level 2 | `2026-10-07-v1` entries with a row | `2026-10-07-v1` rows with reached_level 2 |
|---|---|---|---|---|---|---|
| 2026-12-16 | `2026-10-29-v3` | 9,977 | 9,815 | 5,422 | 1,941 | 1,190 |
| 2026-12-17 | `2026-10-29-v3` | 9,975 | 9,813 | 5,418 | 1,941 | 1,196 |
| 2026-12-18 | `2026-10-29-v3` | 9,974 | 9,812 | 5,408 | 1,941 | 1,193 |
| 2026-12-19 | `2026-10-29-v3` | 9,967 | 9,805 | 5,401 | 1,940 | 1,189 |
| 2026-12-20 | `2026-10-29-v3` | 9,958 | 9,798 | 5,388 | 1,937 | 1,186 |
| 2026-12-21 | `2026-10-29-v3` | 9,956 | 9,796 | 5,305 | 1,937 | 1,175 |
| 2026-12-22 | `2026-10-29-v3` | 9,955 | 9,795 | 5,300 | 1,937 | 1,176 |

## Data

Raw per-observation records are exported weekly as CSV in `scanner_observations/` in this repository. This report is regenerated from the database after each daily run.
