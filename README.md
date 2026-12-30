# lowdown-data

**Lowdown website: https://lowdown-proxy.vercel.app/**

Lowdown is a time-series record of the gap between what the official MCP Registry declares and what is actually observed. It records what changed and when. It does not score, grade, or rank servers.

Monthly report: [2026-11](https://petshopbros.github.io/lowdown-pages/reports/2026-11.html) — what the Registry declared and what was observed during the month, with method and coverage.

This repository holds the public output of Lowdown: a daily summary report and the raw records — Scanner observations, Registry changes, stdio sandbox runs, radar records and ERC-8004 records.

## Contents

| Path | What it is | Updated |
|---|---|---|
| [`REPORT.md`](REPORT.md) | Summary of the most recent Scanner run and the last few runs | Regenerated from the database after Scanner runs |
| `scanner_observations/daily/YYYY/MM/YYYY-MM-DD.csv.gz` | Raw observation records, one gzip-compressed CSV per day (UTC). Columns are listed below. A day with no rows has a header-only file. | Daily, for the previous UTC day |
| `scanner_observations/parquet/YYYY-MM.parquet` | The same records for a completed month, in Parquet (zstd). `metadata` keys are expanded into `m_<key>` columns; nested values (such as `retry`) are JSON strings. | Once a month, for the previous month |
| `registry_changes/daily/YYYY/MM/YYYY-MM-DD.csv.gz` | Changes in Registry declarations detected that day (from 2026-10-19) | Daily, for the previous UTC day |
| `registry_state/snapshots/YYYY-MM-DD.csv.gz` | Full state of Registry declarations as recorded on that day | Once a month |
| `stdio_sandbox/daily/YYYY/MM/YYYY-MM-DD.csv.gz` | stdio sandbox runs: npm and PyPI packages that the Registry declares with `stdio` transport, installed and started once in an isolated sandbox (from 2026-10-23). Columns are listed below. | Daily, for the previous UTC day |
| `radar/daily/YYYY/MM/YYYY-MM-DD.csv.gz` | Radar records: facts marked by ten fixed rules about declared packages and tool definitions (from 2026-10-15). Columns are listed below. | Daily, for the UTC day before yesterday |
| `erc8004_events/daily/YYYY/MM/YYYY-MM-DD.csv.gz` | ERC-8004 identity registry events that Lowdown collected that day: registrations, URI updates and ownership transfers on Base and Ethereum (from 2026-11-05). Days with more than 250,000 rows are split into `YYYY-MM-DD.partNN.csv.gz`. Columns are listed below. | Daily, for the previous UTC day |
| `erc8004_files/daily/YYYY/MM/YYYY-MM-DD.csv.gz` | ERC-8004 registration files that Lowdown opened that day: whether the file could be read, the services it declares and its `x402Support` value (from 2026-11-05). Columns are listed below. | Daily, for the previous UTC day |
| [`MANIFEST.csv`](MANIFEST.csv) | One line per archived file: `dataset`, `day`, `path`, `rows`, `bytes`, `sha256`, `written_at` | With every new file |
| `LICENSE` | CC BY 4.0 | |

### Tool definitions and daily record pages

- This dataset holds hashes of tool schemas and descriptions (`schema_hash`, `desc_hash`, `tool_set_hash`), not the tool definitions themselves. From 2026-10-21 Lowdown keeps the full definitions privately, once per distinct definition, so that changes can be traced. They are not published.
- A [daily record page](https://petshopbros.github.io/lowdown-data/) with [RSS](https://petshopbros.github.io/lowdown-data/feed.xml) and [JSON Feed](https://petshopbros.github.io/lowdown-data/feed.json) summarises each UTC day: Registry declaration changes, observation counts, server-level tool definition change counts, and values first observed. It has no scores or rankings. The pages are generated from the daily JSON files under `docs/days/`. The newest day is always at [`days/latest.json`](https://petshopbros.github.io/lowdown-data/days/latest.json).

### How the archive is kept

- A day is archived only after it has ended (UTC), and only if the number of rows read matches the number of rows in the database.
- Archived files are written once and never rewritten. `MANIFEST.csv` records each file's row count and SHA-256, so any copy can be checked.
- If the database count for an archived day later differs, the file is left unchanged and the difference is reported.
- The daily CSV files are the source of record. The Parquet files are derived from them for analysis.
- Until 2026-10-18 the records were published as one CSV per month (`scanner_observations/YYYY-MM.csv`). Those rows are identical to the daily files for the same days, and the monthly files remain in the Git history.

## What the Scanner observes

- **Fixed sample (`source = scanner`):** 10,000 entries (cohort `2026-10-29-v3`), observed from 2026-10-29. It contains all 5,000 entries of `2026-10-19-v2` (observed since 2026-10-19), which in turn contains all 2,000 entries of the first cohort `2026-10-07-v1` (observed since 2026-10-06). The 3,000 entries added on 2026-10-19 and the 5,000 entries added on 2026-10-29 were selected the same way as the first cohort (a fixed hash order over Registry names, among entries with a probeable remote), with at most 3 entries per remote host; entries of earlier cohorts count toward each host's limit, and no entry was removed. Each cohort is unchanged after selection. These are Registry entries, not operators, and they do not represent the whole Registry. Only entries with a `streamable-http` remote are in scope; stdio-only servers are not observed here (see the stdio sandbox below). The fixed sample is the basis for comparisons over time.
- **Other targets, kept apart from the fixed sample:** the same daily files also hold rows from three other lists, each with its own `source`, so they can be separated or left out:
  - `scanner_requested` (from 2026-10-26): Registry servers that someone looked up on Lowdown and that were not otherwise observed, added to the daily run within daily and total limits. From 2026-11-22 new entries come only from lookups made by AI users.
  - `scanner_rotating` (from 2026-11-09): the remaining Registry entries with a probeable remote, split into groups; one group is observed each day, so each entry is observed every few days. `metadata.rotation` gives the number of groups (`days`) and the entry's `group`.
  - `scanner_declared` (from 2026-11-06): MCP endpoints declared outside the Registry, such as services listed in ERC-8004 registration files; up to 500 a day and 20 per host. These rows have `target_type = mcp_endpoint` and `target_id = endpoint:` + the normalized address. Addresses already probed in the same run are skipped.
  - On 2026-12-16, for example: 9,977 `scanner`, 18,990 `scanner_rotating`, 500 `scanner_declared` and 180 `scanner_requested` rows.
- **Requests per host:** from scanner `0.3.0` (2026-10-19), at most one request is sent to the same host at a time, with up to 8 hosts in parallel. Earlier runs sent up to 8 requests at a time regardless of host.
- **Requests:** `initialize` and `tools/list` only. The Scanner never calls a tool and does not authenticate.
- **Frequency and location:** once per day, from a single network location (GitHub Actions).
- **Redirects** are not followed. `401` and `403` are recorded as the status observed, not as success or failure.
- **Probe method:** every probe is a `POST` JSON-RPC request (`initialize`, then `tools/list`). No `HEAD` or `GET` probes are made, so an HTTP status such as `405` is the server's own answer to that request.
- **Failure stage:** `reached_level` (`0` initialize did not complete, `1` initialize completed and `tools/list` did not, `2` both completed) together with `init_status` and `list_status` in `metadata` shows how far a probe got.
- **Single vantage point:** all probes run from one network location (GitHub Actions). A timeout or refusal means "not reachable from there", not necessarily from everywhere.
- **Retries:** probes that fail in a way that may be temporary (timeout, connection refused or reset, HTTP 408, 429, 5xx) are tried once more a few minutes after the run, one request per host at a time. The retry result is added to the same row under `metadata.retry`. The first-attempt columns are never changed. Rows recorded before retries were introduced have no `retry` key.
- **Registry fallback:** on a day when the Registry list cannot be fetched, the Scanner observes the same cohort using the remote URLs from the previous run. Those rows carry `metadata.registry_fallback: true` with `registry_snapshot_run` and `registry_snapshot_at`, and that day's Registry changes are not reflected.

These are single probes. They describe reachability at one moment, not availability or uptime.

## Observation columns

| Column | Meaning |
|---|---|
| `id` | Row id (ascending) |
| `scan_run_id` | One id per Scanner run |
| `node_id` | Id of the observing Scanner node |
| `target_id` | `mcp:` + Registry server name; `endpoint:` + normalized address for `scanner_declared` rows |
| `target_type` | `mcp_server`; `mcp_endpoint` for `scanner_declared` rows |
| `observed_at` | Time of the first attempt (UTC) |
| `transport` | Remote transport type (`streamable-http`) |
| `http_status` | HTTP status of the last response received; empty if no HTTP response |
| `reached_level` | `0` initialize did not complete, `1` initialize completed and tools/list did not, `2` both completed |
| `latency_ms` | Latency of the initialize request |
| `error_type` | Set only when no HTTP response was received (`timeout`, `dns`, `tls`, `conn_refused`, `conn_reset`, `network_error`), the URL was not called (`blocked_url`), or a 2xx response was not valid JSON-RPC (`invalid_response`) |
| `source` | The list the target came from: `scanner` (fixed sample), `scanner_rotating`, `scanner_requested` or `scanner_declared` (see above) |
| `metadata` | JSON with additional facts, listed below |

Common `metadata` keys: `remote_url`, `remote_index`, `registry_version`, `scanner_version`, `cohort_version`, `cohort_versions` (cohorts the entry belongs to), `scanner_commit`, `registry_fetched_at`, `registry_fallback`, `init_status`, `list_status`, `list_latency_ms`, `list_error_type`, `protocol_version`, `server_version`, `session_id_issued`, `tool_count`, `tools_has_more`, `schema_hash` (tool names and input/output schemas), `desc_hash` (tool names, titles and descriptions), `rpc_error_code`, `www_authenticate`, `www_authenticate_resource_metadata`, `payment`, and `retry` (`retried_at`, `reached_level`, `http_status`, `error_type`, `latency_ms`, `per_host_concurrency`). Tool descriptions themselves are not stored, only their hash.

`payment` (from scanner 0.6.0, 2026-11-12; L402 from 0.6.1; `cause` and the platform, non-standard and JSON-RPC readings from 0.6.2) appears only when `initialize` or `tools/list` returned HTTP 402. It records the payment terms the server stated in that same response; the Scanner sends no extra request, does not pay and does not call tools. Keys: `parse` (`ok`, `none` when the 402 carried no readable terms, `too_large`, `invalid`), `stage` (`initialize` or `tools/list`), `protocol` (`x402`, `mpp` or `l402`), `version` (x402 1 or 2; the L402 `version` parameter when given), `source` (x402 `header` = `PAYMENT-REQUIRED`, or `body`), `options` (x402: `scheme`, `network`, `asset`, `amount` in the asset's smallest unit, `pay_to`, `max_timeout_s`), `challenges` (MPP `WWW-Authenticate: Payment`: `method`, `intent`, `amount`, `currency`, `recipient`), `invoices` (L402 `WWW-Authenticate: L402`: the Lightning invoice's `network` from its prefix and `amount_msat` from its amount field; the token and the invoice itself are not stored), `cause` (`payment_terms` when terms were stated, `platform_limit` when the hosting platform blocked the request — `X-Vercel-Error`, or `alpic/reason` in a JSON-RPC error — with `platform` and `platform_reason`, otherwise `unknown`), `nonstandard` (x402 named in the body but without `x402Version` or with `accepts` as one object, or an MPP challenge carrying only `realm` and `depositUrl`, kept as `realm` and `deposit_url: true` without the URL; x402 inside a JSON-RPC `error.data` is read too), `more` (more options than the 5 kept) and `dropped` (fields left out because their format was not as expected). Only fields that pass a format check are kept; the response text itself is not stored. These are terms as stated, not a check that payment works or that an address is valid.

## Registry change columns

| Column | Meaning |
|---|---|
| `detected_on` | UTC day the change was detected |
| `detected_at` | Time of the Scanner run that detected it (UTC) |
| `scan_run_id` | Id of that Scanner run |
| `name` | Registry server name |
| `kind` | `new`, `removed`, `restored`, `version`, `status`, `remotes`, `packages`, or `description` |
| `old_value`, `new_value` | Value before and after (for `description`, a hash; since 2026-12-20 Lowdown keeps the description text privately, and it is not published) |
| `hosts` | Remote hosts declared by the entry (for `remotes`, hosts before and after combined) |

Registry state snapshots have the columns `name`, `version`, `status`, `remotes_key`, `packages_key`, `desc_hash`, `hosts`, `first_seen_at`, `baseline`, `removed_at`, `updated_at`. Entries present on 2026-10-19, when recording began, are marked `baseline` and their `first_seen_at` is the time of that first run, not the time they first appeared in the Registry.

## stdio sandbox columns

The Scanner covers servers with a remote endpoint. For servers that the Registry declares as npm or PyPI packages with `stdio` transport, Lowdown installs the declared version and the registry's latest version in an isolated sandbox (gVisor; no network, no credentials and no environment variables at start-up; `npm install --ignore-scripts`; PyPI wheels only), starts the server once, sends `initialize` and `tools/list`, and records how far it answered. No tool is called. One row per run.

| Column | Meaning |
|---|---|
| `observed_at` | When the run happened (UTC) |
| `registry_type` | `npm` or `pypi` |
| `ident` | Package name |
| `version` | Package version that was run |
| `registry_name` | The MCP Registry entry that declared the package (empty for the first runs before 2026-10-24) |
| `sources` | Why this version was run, `;`-separated: `declared` (the version the Registry entry declares), `npm_latest` or `pypi_latest` (the registry's latest version at run time) |
| `outcome` | How far it got: `ok` (answered `initialize` and `tools/list`), `exited`, `init_timeout`, `install_not_found`, `install_no_matching_dist` and others, defined in [sandbox/README.md](https://github.com/PetShopBros/lowdown-proxy/blob/main/sandbox/README.md#outcomes) |
| `reached_level` | `0` = no `initialize` answer, `1` = `initialize`, `2` = `tools/list` |
| `tool_count` | Number of tools in its `tools/list` answer (empty when it did not answer) |
| `install_scripts` | `true` when the package declares install scripts. They were not run. |
| `runner_version` | Version of Lowdown's sandbox runner. Runs before 0.2.2 could record `install_version_not_found` from a stale npm cache; such versions were run again and have a later row. |

A row is a fact about one start under these conditions, not a rating of the package: a server that needs an API key or a network connection at start-up records that. Not included: arguments, environment variable names, tool definitions, stderr. As of 2026-12-08 the runs cover 45,931 npm versions of 20,958 packages and 14,682 PyPI versions of 6,011 packages.

Terms: results published from 2026-12-08 are released under CC BY 4.0 and stay published. Results recorded after a later date may be offered under different terms; that date will be announced in advance, and files already here stay here.

## Radar columns

The radar reads the records above every day with ten fixed rules and writes down what deserves a second look. Rules and their exact conditions: [scanner/RADAR.md](https://github.com/PetShopBros/lowdown-proxy/blob/main/scanner/RADAR.md). One row per record. A day's file is written two days later, once the tool-definition rules have confirmed the day.

| Column | Meaning |
|---|---|
| `day` | The UTC day the matched fact belongs to |
| `rule_id` | `P1_npm_deprecated`, `P2_npm_not_found`, `P3_npm_release_after_dormancy`, `P4_pypi_archived`, `P5_pypi_latest_yanked`, `P6_pypi_not_found`, `P7_declared_missing_package`, `R1_first_change_after_stable`, `R2_changed_same_server_version` or `R3_tool_removed` |
| `rule_version` | Version of the rule. Tool-definition records from 2026-12-10 are version 2: only `group_key` changed (Cloudflare Workers namespaces grouped per account) |
| `subject_kind` | `npm`, `pypi` or `server` |
| `subject` | Package name (PyPI normalized per PEP 503) or MCP Registry server name |
| `group_key` | npm scope or Registry namespace shared by same-day records. A shared prefix only, not a statement that one operator made them |
| `evidence` | JSON with the values that matched the rule: versions, day counts, tool counts, which part of the tool list changed. No hashes, remote addresses or raw text |

Package rules cover npm and PyPI packages declared in the MCP Registry; tool-definition rules cover the fixed sample of 10,000 remote servers observed every day. Recorded daily since 2026-10-26; records from 2026-10-15 to 2026-10-25 were computed from existing observations when the radar started. A record is a fact under the rule, not a judgment of the package, the server or its operator, and no record does not mean nothing happened. 2,808 records as of 2026-12-08.

Terms: records published from 2026-12-10 are released under CC BY 4.0 and stay published. Records made after a later date may be offered under different terms; that date will be announced in advance, and files already here stay here.

## ERC-8004 columns

[ERC-8004](https://eips.ethereum.org/EIPS/eip-8004) gives each registered agent an on-chain identity that points to a registration file. Registration is open to anyone, so an entry is a self-declaration, not a verified identity. Lowdown records what was declared and what it found when it looked: whether the registration file opened, and, through the Scanner rows with `source = scanner_declared`, whether a declared MCP endpoint answered. It gives no score or ranking.

`erc8004_events` — one row per registry event, dated by the UTC day Lowdown collected it (block times are not stored; the first days of collection, 2026-11-05, 2026-11-18 and 2026-11-19, contain earlier chain history). Transfers out of the zero address (the mint that comes with every registration) are left out.

| Column | Meaning |
|---|---|
| `chain_id` | 8453 (Base) or 1 (Ethereum) |
| `registry` | Identity registry contract address (lowercase) |
| `block_number`, `tx_hash`, `log_index` | Where the event is on chain, so it can be checked there |
| `kind` | `registered`, `uri_updated` or `transfer` |
| `agent_id` | The agent's number in that registry |
| `uri_scheme` | `https`, `http`, `ipfs`, `data`, `other` or `none` (empty for transfers) |
| `uri` | The registration file address. Empty for `data:` URIs (the file inside the address) and for addresses over 2,048 characters |
| `uri_sha256` | SHA-256 of the full URI as recorded, including `data:` URIs |
| `uri_truncated` | `true` when the URI was over 64 KB and Lowdown kept only its first part (the hash is of that part) |
| `observed_at` | When Lowdown collected the event |

Owner and sender addresses are not part of this dataset. They are public on chain, but Lowdown does not publish wallet-level records of its own.

`erc8004_files` — one row per attempt to read a registration file.

| Column | Meaning |
|---|---|
| `chain_id`, `agent_id` | The agent |
| `fetched_at` | When Lowdown read the file |
| `outcome` | `ok`, `empty_uri`, `unsupported_scheme`, `private_host`, `http_error`, `timeout`, `network`, `too_large`, `invalid_json`, `not_object` or `uri_truncated` |
| `http_status`, `bytes`, `fetch_via` | Response status, size, and how it was read (`https`, `ipfs_gateway` or `data`) |
| `file_sha256` | SHA-256 of the file as read |
| `services` | When `ok`: the declared services as JSON, each with `name`, `endpoint` and `version` only |
| `x402_support` | The file's `x402Support` value: `true`, `false`, or empty when absent or not a boolean. A declaration, not a check that payment works |
| `description_sha256` | SHA-256 of the description text. The text itself and the rest of the file are not included; the hash lets repeated descriptions be counted |

Terms: records published from 2026-12-15 are released under CC BY 4.0 and stay published. Records made after a later date may be offered under different terms; that date will be announced in advance, and files already here stay here.

## Copies

The same files are copied unchanged to [Hugging Face](https://huggingface.co/datasets/art2meta/lowdown-mcp-observations) after each daily archive. This repository is the source of record; `MANIFEST.csv` lets any copy be checked against it.

## License and citation

The data and `REPORT.md` are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt them for any purpose, including commercial use, with attribution.

Suggested attribution:

> Lowdown Scanner data (PetShopBros/lowdown-data), CC BY 4.0, https://github.com/PetShopBros/lowdown-data

When you republish individual records, keep their observation time (`observed_at`, or `data_as_of` for daily records) next to the attribution. Each daily record JSON (`docs/days/YYYY-MM-DD.json`, from 2026-10-22) and each lookup API response include a `source` block with a ready-to-use citation line.

## Source

The Scanner code is in [PetShopBros/lowdown-proxy](https://github.com/PetShopBros/lowdown-proxy) (`scanner/`).
