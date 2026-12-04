# Lowdown Scanner Report: MCP Registry reachability observations

- **Data as of:** 2026-12-04 01:52 UTC (2026-12-04 10:52 KST), the end of the most recent Scanner run
- **Report generated:** 2026-12-04 02:10 UTC
- **Observation period:** 2026-10-06 to 2026-12-04 (UTC)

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
| Cohort entries with at least one observation row in this run | 9,845 |
| Cohort entries with no observation row in this run | 155 |
| Entries of the earlier cohort `2026-10-07-v1` with at least one observation row (of 2,000) | 1,949 |
| Observation rows in this run (an entry with several remotes has several rows) | 10,002 |
| Rows where the Scanner did not call the URL (blocked by its safety checks) | 1 |
| Probe attempts (observation rows minus rows not called) | 10,001 |

## Reach level of probe attempts

| reached_level | Meaning | Count (of 10,001 probe attempts) |
|---|---|---|
| 2 | initialize and tools/list completed | 5,486 |
| 1 | initialize completed; tools/list did not | 45 |
| 0 | initialize did not complete | 4,470 |

## HTTP status of probe attempts

| HTTP status | Count (of 10,001) |
|---|---|
| 200 | 5,514 |
| 401 | 3,089 |
| no HTTP response | 420 |
| 404 | 321 |
| 302 | 169 |
| 503 | 86 |
| 402 | 61 |
| 502 | 61 |
| 301 | 33 |
| 403 | 30 |
| 530 | 30 |
| 400 | 29 |
| 405 | 27 |
| 500 | 25 |
| 308 | 23 |
| 429 | 22 |
| 307 | 20 |
| 410 | 19 |
| 526 | 5 |
| 421 | 4 |
| 525 | 4 |
| 202 | 2 |
| 522 | 2 |
| 201 | 1 |
| 451 | 1 |
| 501 | 1 |
| 521 | 1 |
| 523 | 1 |

## Error types of probe attempts

| error_type | Count (of 10,001) |
|---|---|
| none | 9,563 |
| dns | 240 |
| timeout | 87 |
| tls | 64 |
| invalid_response | 18 |
| conn_refused | 14 |
| conn_reset | 14 |
| network_error | 1 |

## Hosts of probe attempts

A host is the hostname of a remote URL. Several entries can share one host, and one operator can use several hosts, so host counts are not operator counts. Host names are not listed.

| Measure | Value |
|---|---|
| Distinct hosts among probe attempts | 9,133 |
| Distinct hosts with at least one reached_level 2 row | 4,869 |
| Share of probe attempts on the most frequent host | 2.1% |
| Share of probe attempts on the three most frequent hosts | 4.2% |

## Last 7 runs

Totals change when the cohort changes. To compare across the change, use the `2026-10-07-v1` columns, which count only entries of the earlier cohort.

| Run date (UTC) | Cohort | Observation rows | Entries with a row | Rows with reached_level 2 | `2026-10-07-v1` entries with a row | `2026-10-07-v1` rows with reached_level 2 |
|---|---|---|---|---|---|---|
| 2026-11-28 | `2026-10-29-v3` | 10,009 | 9,852 | 5,494 | 1,950 | 1,207 |
| 2026-11-29 | `2026-10-29-v3` | 10,008 | 9,850 | 5,485 | 1,950 | 1,204 |
| 2026-11-30 | `2026-10-29-v3` | 10,008 | 9,850 | 5,461 | 1,950 | 1,203 |
| 2026-12-01 | `2026-10-29-v3` | 10,007 | 9,849 | 5,487 | 1,950 | 1,208 |
| 2026-12-02 | `2026-10-29-v3` | 10,004 | 9,846 | 5,501 | 1,949 | 1,211 |
| 2026-12-03 | `2026-10-29-v3` | 10,003 | 9,845 | 5,468 | 1,949 | 1,206 |
| 2026-12-04 | `2026-10-29-v3` | 10,002 | 9,845 | 5,486 | 1,949 | 1,207 |

## Data

Raw per-observation records are exported weekly as CSV in `scanner_observations/` in this repository. This report is regenerated from the database after each daily run.
