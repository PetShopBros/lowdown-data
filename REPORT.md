# Lowdown Scanner Report: MCP Registry reachability observations

- **Data as of:** 2027-01-02 01:33 UTC (2027-01-02 10:33 KST), the end of the most recent Scanner run
- **Report generated:** 2027-01-02 03:22 UTC
- **Observation period:** 2026-10-06 to 2027-01-02 (UTC)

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
| Cohort entries with at least one observation row in this run | 9,697 |
| Cohort entries with no observation row in this run | 303 |
| Entries of the earlier cohort `2026-10-07-v1` with at least one observation row (of 2,000) | 1,925 |
| Observation rows in this run (an entry with several remotes has several rows) | 9,863 |
| Rows where the Scanner did not call the URL (blocked by its safety checks) | 2 |
| Probe attempts (observation rows minus rows not called) | 9,861 |

## Reach level of probe attempts

| reached_level | Meaning | Count (of 9,861 probe attempts) |
|---|---|---|
| 2 | initialize and tools/list completed | 5,301 |
| 1 | initialize completed; tools/list did not | 51 |
| 0 | initialize did not complete | 4,509 |

## HTTP status of probe attempts

| HTTP status | Count (of 9,861) |
|---|---|
| 200 | 5,336 |
| 401 | 3,010 |
| no HTTP response | 489 |
| 404 | 347 |
| 302 | 168 |
| 503 | 97 |
| 502 | 64 |
| 402 | 48 |
| 403 | 37 |
| 301 | 30 |
| 410 | 28 |
| 405 | 27 |
| 308 | 26 |
| 530 | 26 |
| 500 | 25 |
| 400 | 24 |
| 307 | 22 |
| 429 | 22 |
| 522 | 15 |
| 525 | 7 |
| 526 | 5 |
| 421 | 4 |
| 201 | 1 |
| 406 | 1 |
| 451 | 1 |
| 523 | 1 |

## Error types of probe attempts

| error_type | Count (of 9,861) |
|---|---|
| none | 9,349 |
| dns | 225 |
| timeout | 138 |
| tls | 84 |
| conn_reset | 25 |
| conn_refused | 24 |
| invalid_response | 15 |
| network_error | 1 |

## Hosts of probe attempts

A host is the hostname of a remote URL. Several entries can share one host, and one operator can use several hosts, so host counts are not operator counts. Host names are not listed.

| Measure | Value |
|---|---|
| Distinct hosts among probe attempts | 8,993 |
| Distinct hosts with at least one reached_level 2 row | 4,700 |
| Share of probe attempts on the most frequent host | 2.1% |
| Share of probe attempts on the three most frequent hosts | 4.3% |

## Last 7 runs

Totals change when the cohort changes. To compare across the change, use the `2026-10-07-v1` columns, which count only entries of the earlier cohort.

| Run date (UTC) | Cohort | Observation rows | Entries with a row | Rows with reached_level 2 | `2026-10-07-v1` entries with a row | `2026-10-07-v1` rows with reached_level 2 |
|---|---|---|---|---|---|---|
| 2026-12-27 | `2026-10-29-v3` | 9,875 | 9,713 | 5,312 | 1,927 | 1,171 |
| 2026-12-28 | `2026-10-29-v3` | 9,875 | 9,713 | 5,290 | 1,927 | 1,168 |
| 2026-12-29 | `2026-10-29-v3` | 9,874 | 9,711 | 5,264 | 1,927 | 1,167 |
| 2026-12-30 | `2026-10-29-v3` | 9,872 | 9,709 | 5,274 | 1,927 | 1,170 |
| 2026-12-31 | `2026-10-29-v3` | 9,869 | 9,706 | 5,187 | 1,926 | 1,152 |
| 2027-01-01 | `2026-10-29-v3` | 9,869 | 9,703 | 5,304 | 1,926 | 1,168 |
| 2027-01-02 | `2026-10-29-v3` | 9,863 | 9,697 | 5,301 | 1,925 | 1,172 |

## Data

Raw per-observation records are exported weekly as CSV in `scanner_observations/` in this repository. This report is regenerated from the database after each daily run.
