# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [0.4.4] - 2026-12-23

### Fixed

- `--transport stdio` ignored SIGTERM and SIGINT, so the process kept running; both now end it.
- A redirect loop or an undecodable upstream body is reported as `upstream_unavailable` instead of `internal`.
- A call queued behind a slow cBioPortal request waits at most `max_wait_s` and then answers `rate_limited`; before, the wait was unbounded.
- `_meta.next_commands` no longer suggests `get_mutation_hotspots` with an indel or splice change it rejects, nor the same truncated `get_gene_alteration_frequency` call again at `max_studies=10`.

### Changed

- Upgrade the locked dependency set (`fastapi` 0.168, `fastmcp` 4.2.11, `mcp` 2.4, `uvicorn` 0.58, `ruff` 0.17.8, `mypy` 2.5, `filelock` 4.7) and `github/codeql-action` 4.39.6.
- The container security workflow has a job timeout.

## [0.4.3] - 2026-12-07

### Fixed

- Align `docker/docker-compose.npm.yml` with the fleet deploy contract (`GF_IMAGE` digest reference; attach single service only to `npm_proxy_network`).

## [0.4.2] - 2026-12-07

### Changed

- Refresh Docker base image (`python:3.14-slim@sha256:f57c4c23b985`) and runtime Python dependencies (`filelock` 4.3.0 and dependency group updates).
- Pin shared container release workflow to `genefoundry-router` `v0.16.2`, tighten workflow permissions, and update GitHub Actions pins.
- Refresh `CITATION.cff` metadata.

## [0.4.1] - 2026-12-03

### Changed

- Re-vendor fleet conformance gates (`behaviour.py` validates `untrusted_text` UTC-Z `retrieved_at`; `conformance.py` checks foreign `Origin` rejection on POST/OPTIONS).
- Remove legacy `docker.yml` workflow, add `make lint-all`, split CI into static checks + single coverage test run, pin/cache `uv` in `conformance.yml`, and set timeouts in `security.yml`.

## [0.4.0] - 2026-11-26

### Added

- Paged tools (`search_studies`, `get_gene_mutations`, `list_cancer_types`) report
  `_meta.pagination` with `total_count`, `has_more`, `next_cursor` (always `null`: paging is
  by offset) and `next_offset` (Response-Envelope Standard v1 §5). The top-level `total`,
  `truncated` and `next_offset` are unchanged.

## [0.3.0] - 2026-11-26

### Added

- Response-Envelope Standard v1.2: every successful data result carries `_meta.source`,
  `_meta.data_version` and `_meta.retrieved_at`. For the live API the version is the portal
  and database version of `/api/info` and the time is the oldest upstream fetch behind the
  result (a cache hit keeps the time of the fetch that filled its entry).
  `get_mutation_hotspots` answers from the bundled snapshot and names it: source
  `cancerhotspots`, the snapshot's version and the time it was downloaded.
- `hotspots_provenance.json` records `retrieved_at`; `scripts/build_hotspots.py` writes it. For
  the shipped snapshot the download time was not recorded, so it is the time the snapshot was
  first committed.
- Schema tests: every data tool result is validated against the vendored
  `envelope-v1.2.schema.json` (genefoundry-envelope v1.2.0, sha256-pinned).

### Changed

- **Breaking:** the primary payload key is now `results` (lists) or `result` (`get_study`),
  per Response-Envelope Standard v1 §1. It was `studies`, `study`, `variants`, `positions`,
  `cancer_types` and `hotspots`.
- **Breaking:** the top-level `retrieved_at` of `get_mutation_hotspots` is the snapshot's
  download time, no longer the time of the call.
- Re-vendored `tests/conformance/behaviour.py` from genefoundry-router (v1.2 provenance check).

### Deprecated

- The top-level `data_version` and `retrieved_at` of a data result. Read them from `_meta`;
  the top-level copies will be removed in the next minor release.

## [0.2.0] - 2026-11-20

Agent UX evaluation (`docs/benchmarks/`): five rounds with Claude Code and Antigravity (Codex in
rounds 1-2 only; see `agent-ux-results.md`).

### Added

- `get_mutation_hotspots(response_mode=)`: `compact` (default) leaves out the per-tumour-type
  maps, `standard`/`full` keep them. With a residue it also answers `residue_is_hotspot`,
  and a `note` says that "not a hotspot" does not mean benign.
- Three-letter and mixed protein changes (`p.Gly12Cys`, `Arg175His`, `G12Cys`) are converted to
  one-letter form; an unknown code (`Gly12Xyz`) is `invalid_input`, never a silent zero.
- An unknown study ID returns close `candidates` with `get_study` next steps.
- `get_study` returns `pmids` (every PMID) and `not_exposed`; frequency rows carry `assembly`;
  the pan-cancer default (`msk_impact_2017`) adds a top-level `warning`.
- Agent UX protocol, frozen tasks and harness (`scripts/agent_ux_*.{sh,py}`).

### Changed

- `is_hotspot` for a protein change is true only if that change was seen at a hotspot
  residue (EGFR L858Q was reported as a hotspot with 0 tumours). A substitution query no
  longer returns indel or splice regions.
- Study rows carry the primary `pmid` plus `more_pmids` instead of the full comma-joined list;
  `get_study` lists molecular profiles as IDs.
- `search_studies` matches query words in any order (`_` separates words).
- A licence-blocked study suggests the same call with `include_restricted=true`; giving
  both `study_ids` and `cancer_type` suggests each one alone.
- The cohort note is shorter and says the denominator covers the whole study;
  `get_diagnostics` states that its counters are process-wide.
- `list_cancer_types(query=)` lists an exact name or code match first (`luad` before `lais`).
- `get_study`'s suggested frequency call for a restricted study carries
  `include_restricted=true`; an Ensembl / HGNC-ID gene error says `hgnc_resolve_symbol` is a
  router tool. `get_mutation_hotspots` says `variant_tumor_count` is the change's largest count
  over the calls.

## [0.1.0] - 2026-11-20

### Added

- Read-only MCP server over the public cBioPortal web API (`api.cbioportal.org`) plus a
  bundled Cancer Hotspots v2 + 3D snapshot (ODbL 1.0).
- Tools: `get_gene_alteration_frequency` (entry point), `search_studies`, `get_study`,
  `get_gene_mutations`, `get_mutation_position_counts`, `list_cancer_types`,
  `get_mutation_hotspots`, `get_server_capabilities`, `get_diagnostics`.
- cBioPortal llms.txt policy: filtered requests only, one request in flight, 0.5 s spacing,
  cache keyed on `/api/info` `dbVersion`, exponential backoff on 429 honouring `Retry-After`,
  at most 10 studies per call; 8 MiB decoded-byte cap and a 32 MiB byte-budgeted cache and a single-origin URL guard.
- Frequencies are samples altered / samples profiled for the gene (panel-aware), per study,
  with cohort, licence, citation and import date on every row; NC/ND studies are excluded
  unless `include_restricted=true` and stay flagged.
- `scripts/build_hotspots.py` rebuilds the hotspot tables from a pinned, sha256-verified
  genome-nexus-importer commit.
