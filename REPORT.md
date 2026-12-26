# Lowdown Scanner Report: MCP Registry reachability observations

- **Data as of:** 2026-12-26 07:34 UTC (2026-12-26 16:34 KST), the end of the most recent Scanner run
- **Report generated:** 2026-12-26 09:13 UTC
- **Observation period:** 2026-10-06 to 2026-12-26 (UTC)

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
| Cohort entries with at least one observation row in this run | 9,716 |
| Cohort entries with no observation row in this run | 284 |
| Entries of the earlier cohort `2026-10-07-v1` with at least one observation row (of 2,000) | 1,928 |
| Observation rows in this run (an entry with several remotes has several rows) | 9,878 |
| Rows where the Scanner did not call the URL (blocked by its safety checks) | 1 |
| Probe attempts (observation rows minus rows not called) | 9,877 |

## Reach level of probe attempts

| reached_level | Meaning | Count (of 9,877 probe attempts) |
|---|---|---|
| 2 | initialize and tools/list completed | 5,325 |
| 1 | initialize completed; tools/list did not | 57 |
| 0 | initialize did not complete | 4,495 |

## HTTP status of probe attempts

| HTTP status | Count (of 9,877) |
|---|---|
| 200 | 5,366 |
| 401 | 3,017 |
| no HTTP response | 462 |
| 404 | 339 |
| 302 | 168 |
| 503 | 130 |
| 502 | 63 |
| 402 | 48 |
| 301 | 33 |
| 403 | 30 |
| 410 | 30 |
| 429 | 29 |
| 500 | 27 |
| 308 | 25 |
| 400 | 25 |
| 405 | 25 |
| 530 | 22 |
| 307 | 17 |
| 525 | 5 |
| 421 | 4 |
| 526 | 4 |
| 521 | 2 |
| 523 | 2 |
| 201 | 1 |
| 406 | 1 |
| 451 | 1 |
| 522 | 1 |

## Error types of probe attempts

| error_type | Count (of 9,877) |
|---|---|
| none | 9,387 |
| dns | 219 |
| timeout | 130 |
| tls | 82 |
| conn_refused | 23 |
| conn_reset | 19 |
| invalid_response | 16 |
| network_error | 1 |

## Hosts of probe attempts

A host is the hostname of a remote URL. Several entries can share one host, and one operator can use several hosts, so host counts are not operator counts. Host names are not listed.

| Measure | Value |
|---|---|
| Distinct hosts among probe attempts | 9,013 |
| Distinct hosts with at least one reached_level 2 row | 4,727 |
| Share of probe attempts on the most frequent host | 2.1% |
| Share of probe attempts on the three most frequent hosts | 4.3% |

## Last 7 runs

Totals change when the cohort changes. To compare across the change, use the `2026-10-07-v1` columns, which count only entries of the earlier cohort.

| Run date (UTC) | Cohort | Observation rows | Entries with a row | Rows with reached_level 2 | `2026-10-07-v1` entries with a row | `2026-10-07-v1` rows with reached_level 2 |
|---|---|---|---|---|---|---|
| 2026-12-21 | `2026-10-29-v3` | 9,956 | 9,796 | 5,305 | 1,937 | 1,175 |
| 2026-12-22 | `2026-10-29-v3` | 9,955 | 9,795 | 5,300 | 1,937 | 1,176 |
| 2026-12-23 | `2026-10-29-v3` | 9,955 | 9,794 | 5,356 | 1,937 | 1,182 |
| 2026-12-24 | `2026-10-29-v3` | 9,088 | 9,044 | 4,703 | 1,377 | 705 |
| 2026-12-25 | `2026-10-29-v3` | 9,920 | 9,758 | 5,309 | 1,931 | 1,174 |
| 2026-12-26 | `2026-10-29-v3` | 9,878 | 9,716 | 5,237 | 1,928 | 1,161 |
| 2026-12-26 | `2026-10-29-v3` | 9,878 | 9,716 | 5,325 | 1,928 | 1,174 |

## Data

Raw per-observation records are exported weekly as CSV in `scanner_observations/` in this repository. This report is regenerated from the database after each daily run.
