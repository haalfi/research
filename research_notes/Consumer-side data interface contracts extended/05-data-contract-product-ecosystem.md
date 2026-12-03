# Data-contract, data-product and data-engineering specification ecosystem (track 05)

Access date for all sources: 2026-12-03. Labels: [F] first-hand spec or repo text read, [S] secondary, [I] inference.
Repos were read via `git clone` of the default branch (main, except where noted) into the scratchpad. github.com URLs below are citation links to the same files.
Concern numbers follow the brief: 1 bitemporal versions, 2 transport integrity, 3 requests/schedules, 4 cadence/deadline/calendar, 5 retries, 6 delivery identity/revision, 7 publication time/revision order metadata, 8 redaction, 9 delivery shape, 10 per-rule SLO and failure class, 11 execution evidence.

## Q1. Did anything in the Bitol family change between 2026-11-19 and 2026-12-03 that moves a concern to native?

### Takeaway
No. In the window, ODCS `main` gained one vendor-list entry, the TSC repo gained one new RFC (0068 ODMS, a mesh inventory), and ODPS and OORS did not change. No release, no tag, and no RFC vote touches the 11 concerns. RFC 0052 (blob) and RFC 0040 (OOCS) are still open.

### Cited Findings
- **ODCS tags:** the latest tag is `v3.2.0`. No `v3.2.x` or `v3.3.0` tag exists [F] — `git ls-remote --tags` on [open-data-contract-standard](https://github.com/bitol-io/open-data-contract-standard).
- **ODCS default branch:** the default branch is `dev`. Its head is 7c7597e (2026-11-17), the same commit the verified report read. Nothing landed on `dev` after 2026-11-17 [F] — [CHANGELOG (dev)](https://github.com/bitol-io/open-data-contract-standard/blob/dev/CHANGELOG.md).
- **ODCS `main` in the window:**
  - Head 67bc2b9 (2026-12-02) merges 635a5da (2026-11-30).
  - That merge adds one line to `vendors.md`: "odcr – Open Data Contract Runtime … enforces ODCS v3 contracts where data lands: batch, CDC, streaming … and files … freshness from slaProperties, source-to-target reconciliation" [F text; tool claims S] — [vendors.md](https://github.com/bitol-io/open-data-contract-standard/blob/main/vendors.md).
  - The schema and spec text did not change in the window [F].
- **ODCS `main` vs `dev` schema:** the two `odcs-json-schema-v3.2.0.json` files differ only in `relationships[].type`. `main` still has `enum: ["foreignKey"]`; `dev` removed it (PR #355, 2026-11-17). Not concern-relevant [F] — [schema folder](https://github.com/bitol-io/open-data-contract-standard/tree/main/schema).
- **ODPS (Bitol):**
  - The current version is **v1.1.0 "APPROVED"**. Tags: v0.9.0, v1.0.0, v1.1.0 [F].
  - The last `main` commit is 5f54a17 (2026-09-11). Nothing changed in the window [F] — [ODPS CHANGELOG](https://github.com/bitol-io/open-data-product-standard/blob/main/CHANGELOG.md).
- **OORS:**
  - The only tag is v0.8.0. The CHANGELOG top entry is "v0.8.1 - DRAFT", whose PR merged 2026-11-09 [F].
  - No commit landed after 2026-11-09 [F] — [OORS CHANGELOG](https://github.com/bitol-io/open-observability-results-standard/blob/main/CHANGELOG.md).
  - The TSC index lists an "OORS v1.0.0" bucket that holds only the shared RFCs 0035 (vendor attribution) and 0050 (variables). OORS v1.0.0 is not released [F] — [rfcs/README.md](https://github.com/bitol-io/tsc/blob/main/rfcs/README.md).
  - v0.8.1 was already covered by the first run's track 01 [F, research_notes/.../01-bitol-family-first-hand.md].
- **TSC repo:**
  - The last commit is ae71c5b (2026-11-19 10:52 −0500).
  - Window commits touch only `rfcs/0068-odms.md` and the README index [F] — [tsc](https://github.com/bitol-io/tsc).
- **RFC 0068 "Open Data Mesh Standard (ODMS)":**
  - Proposed 2026-11-19. Defines a `kind: DataMesh` document of domains, owners, products, contracts and policies.
  - It "composes the existing Bitol standards by reference and adds no schema, product or contract of its own". Its governance policies are "in the engine's language" (OPA) [F] — [0068-odms.md](https://github.com/bitol-io/tsc/blob/main/rfcs/0068-odms.md).
  - It touches none of the 11 concerns [I].
- **RFC 0067 OUCS** (use-case standard) was added 2026-11-10, before the window. It is not concern-relevant [F title / I] — [0067-oucs.md](https://github.com/bitol-io/tsc/blob/main/rfcs/0067-oucs.md).
- **Open RFCs unchanged in the window:** 0040 OOCS, 0052 blob logicalType, 0055 Delta server type, 0056 OAAS, 0060 DQ dimensions, 0062 signatures, 0063 single artifact, 0064 MCP server type, 0065 OData server type, 0066. None has a commit after 2026-10-20, except 0056 (2026-11-10) [F, git log on main] — [rfcs/README.md](https://github.com/bitol-io/tsc/blob/main/rfcs/README.md).
- **Approved RFC dashboard:** no ODCS v3.3.0 section exists, so no RFC is approved for a release after v3.2.0 [F] — [rfcs/README.md#approved-rfcs](https://github.com/bitol-io/tsc/blob/main/rfcs/README.md#approved-rfcs).

### Inferences
- The verified report's watch item stands unchanged. RFC 0052 or 0040 is the only Bitol path to native coverage of concerns 2, 3 and 9, and neither moved [I].
- RFC 0062 (signatures, open) might later bear on concern 2 for contract documents themselves, but not for delivered bytes. It was not read in depth in this track [I].

### Gaps
- GitHub releases, issues and PR discussions were not readable: the `gh api` scope was refused for these repos. A TSC vote recorded only in meeting notes outside the repo would be missed.
- The branch guard allows reading only `main` (and the cloned default branch). Unmerged feature branches of the Bitol repos were not inspected.

## Q2. Open Data Mesh DPDS: does it add native coverage, especially through consumer-side "expectations" or DataStoreAPI?

### Takeaway
No. DPDS 1.0.0 is a port-and-component envelope. `promises`, `expectations` and `obligations` are slots that hold an external specification by reference (`specification` + `definition`), with no SLA, schedule or delivery semantics of their own. Its "expectations" are the producer's expectations of consumers (audience, usage), not consumer-side expectations of a provider. DataStoreAPI (DSAS 1.0.0) adds a JDBC/ODBC connection and table catalogue, including partitions, but nothing on the 11 concerns beyond what ODCS `servers`/`schema` hold.

### Profile
- **Version:** DPDS 1.0.0 (also 1.0.0-DRAFT). Semver; minor versions must stay backward compatible [F] — [dpds/1.0.0.md#versions](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md#versions).
- **Schema:** JSON Schema draft 2020-12, `$id` `https://dpds.opendatamesh.org/resources/schemas/1.0.0-DRAFT.json` (the `latest/schema.json` file) [F] — [schemas/](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/tree/main/schemas).
- **Governance:**
  - A TSC of at most 15 members, with at most two per company. Applications go to an `@quantyca.it` address [F] — [GOVERNANCE.md](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/GOVERNANCE.md).
  - Maintainers come from Quantyca and Blindata [F] — [MAINTAINERS.md](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/MAINTAINERS.md).
- **Cadence:** the last repo commit is 2025-01-14 ("Added site pages for SAS"); the last schema change is 2025-01-07. Nothing has changed for about 23 months [F].
- **License:** Apache 2.0 [F].
- **Tooling:** no Python validator found. The ODM platform tooling was not checked [gap].
- **Adoption:** no evidence gathered beyond the maintainers' companies [gap].

### Cited Findings
- **Promises, expectations, obligations:** the spec defines them via "promises theory".
  - Expectations: "the data product declares how it wants the port to be used by its consumers. Expectations are the inverse of promises" [F] — [dpds/1.0.0.md#definitions](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md#definitions).
  - Promises Object fields: `platform`, `servicesType`, `api`, `depreceationPolicy` [sic], `slo` [F] — [#promises-object](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md#promises-object).
  - Expectations Object fields: `audience`, `usage` [F] — [#expectations-object](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md#expectations-object).
  - Obligations Object fields: `termsAndConditions`, `billingPolicy`, `sla` [F] — [#obligations-object](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md#obligations-object).
- **Opaque payloads:** each of those fields is a Standard Definition Object with required `specification`, `definition` (object, string or reference) and `version`. The payload's meaning belongs to whatever spec it names [F] — [#standard-definition-component](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md#standard-definition-component).
- **API recommendations:** OpenAPI is recommended for REST, AsyncAPI for streaming and the DataStore API Specification for datastore services [F] — [#promises-object](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md#promises-object).
- **DSAS 1.0.0:**
  - Describes database services, JDBC/ODBC connection protocols and tables.
  - `tableType` is one of EXTERNAL, VIEW, …, ICEBERG, PARTITIONED.
  - The Table Partition Object has `columns`, `intervalType` (TIME-UNIT, INTEGER-RANGE, INGESTION-TIME, COLUMN-VALUE) and `interval` [F] — [dsas/1.0.0.md](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dsas/1.0.0.md).

### Per-concern coverage (DPDS 1.0.0 / DSAS 1.0.0)
| # | Class | Spec section | Label |
|---|---|---|---|
| 1 | None: only component `version` (semver); no valid/knowledge time | [#standard-definition-component](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md#standard-definition-component) | F |
| 2 | None | (whole spec searched) | F |
| 3 | Custom (Specification Extensions `x-`) or delegated to OpenAPI | [#promises-object](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md#promises-object) | F |
| 4 | Custom: `slo`/`sla` are opaque payloads of a named external spec | [#obligations-object](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md#obligations-object) | F |
| 5 | None | — | F |
| 6 | None | — | F |
| 7 | None | — | F |
| 8 | None | — | F |
| 9 | Partial native, SQL tables only: DSAS partitions; files none | [dsas/1.0.0.md#table-partition-object](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dsas/1.0.0.md) | F |
| 10 | Custom (opaque `slo`) | [#promises-object](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md#promises-object) | F |
| 11 | None: an observability *port* is an interface, not a run record | [#observability-port-component](https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md) | F |

### Inferences
- DPDS overlaps Bitol ODPS (product + ports + contract references) and would add a second product envelope. It moves no concern [I].
- The promises/expectations/obligations split is useful vocabulary for the report's prose. A one-sided consumer contract is all "expectations" in the everyday sense, which is the opposite of the DPDS meaning [I].

### Gaps
- Adoption and tooling (odm-platform, any Python validator) were not verified.
- The `dpds.opendatamesh.org` site itself was not fetched; the repo docs were read instead.

## Q3. Linux Foundation Open Data Product Specification (opendataproducts.org): does its SLA, DQ, access or contract model add native coverage?

### Takeaway
ODPS (LF) **4.2** (final, 2026-10-26) adds no native coverage beyond what ODCS already has.
- Its SLA is a closed enum of 11 dimensions with `objective`, `unit` and `weight`, with no deadline, calendar or consequence.
- Its DQ object is 8 dimension names plus executable "as code" payloads.
- `dataAccess` has a per-access-profile `checksum` string and `compression`/`format` enums. That is weaker than a Data Package manifest for concern 2 and duplicates ODCS servers.
- Its Data Contract object only references ODCS/DCS by id, type and version.

This is not the Bitol ODPS; it overlaps it.

### Profile
- **Version:** **4.2**, "Final release". Commit "Release ODPS 4.2" dated 2026-10-26. 4.1 repo last updated 2026-11-03 with a "4.2 latest-version notice"; 4.0 last updated 2025-12-17 [F] — [index.html.md](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/index.html.md).
- **Schema:** JSON Schema draft 2020-12 (`odps.json`) plus a YAML schema [F] — [odps.json](https://opendataproducts.org/v4.2/schema/odps.json) / [repo](https://github.com/Open-Data-Product-Initiative/v4.2/tree/main/source/schema).
- **Governance:** "Development of the specification is under the umbrella of the Linux Foundation". Apache 2.0 [F] — [opendataproducts.org/v4.2](https://opendataproducts.org/v4.2/). The concrete governance body and process were not examined [gap].
- **Cadence:** one repo per minor version. 4.0 → 4.1 → 4.2 over about 12 months [F, repo dates].
- **Tooling:**
  - PyPI `open-data-products` 0.9.0 (2026-11-27, 34 releases): "Python SDK and AI agent toolkit for the OpenDataProducts.org standards family, supporting ODPS, ODPC…" [F PyPI metadata] — [pypi.org/project/open-data-products](https://pypi.org/project/open-data-products/).
  - The SDK page says to install it with `pip install open-data-products` [F] — [opendataproducts.org/sdk](https://opendataproducts.org/sdk/).
- **Adoption:** not verified [gap].

### Cited Findings
- **SLA:**
  - `SLA.declarative.<profile>.dimensions[]` items have `dimension`, `objective`, `unit` and `weight`.
  - `SLA.executable[]` items have `dimension`, `type` (monitoring system, e.g. Prometheus), `reference` and `spec` ("inline YAML, plain string, or URL") [F] — [includes/_sla.md](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/includes/_sla.md) / [#data-sla](https://opendataproducts.org/v4.2/#data-sla).
  - The JSON Schema `SLADimension.dimension` enum is: latency, uptime, responseTime, errorRate, endOfSupport, endOfLife, updateFrequency, timeToDetect, timeToNotify, timeToRepair, emailResponseTime [F] — [odps.json `$defs/SLADimension`](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/schema/odps.json).
  - `errorRate` = "Maximum tolerated errors in data, percentage"; `updateFrequency` = "how often data is updates" [sic] [F] — [_sla.md](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/includes/_sla.md).
- **Data quality:** the DQ dimension enum is accuracy, completeness, conformity, consistency, coverage, timeliness, validity, uniqueness. Rules are delegated to executable payloads [F] — [_qa.md](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/includes/_qa.md).
- **Data access:**
  - `dataAccess.<profile>` has `outputPortType`, `format` (enum: TOON, JSON, JSONL, XML, CSV, Excel, Parquet, zip, plain text, GraphQL, MCP), `compression`, `specification` (enum: OAS, RAML, Slate, MCP), `authenticationMethod`, `accessURL`, `specsURL`, `documentationURL` and `contract` (a reference to a named contract profile) [F] — [_dataaccess.md](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/includes/_dataaccess.md) / [odps.json](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/schema/odps.json).
  - `checksum`: "File hash/checksum value, useful for verifying data integrity after download". It is a plain string with no algorithm field (`hashType` exists only under `dataOps.build`) [F] — [_dataaccess.md](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/includes/_dataaccess.md); [_dataops.md](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/includes/_dataops.md).
- **Data contract:**
  - Named contract profiles; `default` is required in 4.2. Each profile has `id`, `type` (e.g. ODCS), `contractVersion`, `contractURL` or `$ref`, or inline `spec` [F] — [_datacontract.md](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/includes/_datacontract.md).
  - Its examples use `type: ODCS`, `contractVersion: 2.2.2` [F].
- **Extensions:** the spec text points to an "x-" extension mechanism [F — _sla.md].
  - No `^x-` patternProperties appear in `odps.json`; its `patternProperties` are language keys (`^[a-z]{2}$`) only [F, schema grep].
  - Whether the schema rejects `x-` keys was not tested [gap].

### Per-concern coverage (LF ODPS 4.2)
| # | Class | Spec section | Label |
|---|---|---|---|
| 1 | None (product `version` only) | [#data-product-details](https://opendataproducts.org/v4.2/#data-product-details) | F |
| 2 | Native but weak: one `checksum` string per access profile, no algorithm, no size, no file catalogue | [_dataaccess.md](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/includes/_dataaccess.md) | F |
| 3 | None (`specification: OAS` points to OpenAPI) | [#data-access](https://opendataproducts.org/v4.2/#data-access) | F |
| 4 | Native, frequency only: `updateFrequency` objective + unit; no deadline, calendar or tolerance. Duplicates ODCS SLA `frequency` | [#data-sla](https://opendataproducts.org/v4.2/#data-sla) | F |
| 5 | None | — | F |
| 6 | None | — | F |
| 7 | None | — | F |
| 8 | None | — | F |
| 9 | Partial native: `format` enum and `compression`; no dialect, population or tokens | [_dataaccess.md](https://github.com/Open-Data-Product-Initiative/v4.2/blob/main/source/includes/_dataaccess.md) | F |
| 10 | Partial native: SLA/DQ dimension + objective + unit + `weight`; no consequence, no failure class | [#data-sla](https://opendataproducts.org/v4.2/#data-sla), [#data-quality](https://opendataproducts.org/v4.2/#data-quality) | F |
| 11 | None | — | F |

### Inferences
- LF ODPS 4.2 offers nothing native that ODCS v3.2.0 SLA/quality and Bitol ODPS lack for these concerns. Adding it would create a second, overlapping product model [I].
- The single-string `checksum` is less precise than Data Package `hash` with an algorithm prefix (already in the set) [I].

### Gaps
- The LF governance body and charter page were not read.
- Named adopters were not verified.

## Q4. dbt model contracts / sources: is there an openly specified YAML schema?

### Takeaway
No official, versioned open specification exists. dbt's YAML is defined by the dbt product documentation. `dbt-labs/dbt-jsonschema` is an editor-assist JSON Schema, not a normative spec. Reject for the set. Two semantics are worth citing as precedent: source `freshness` with `warn_after`/`error_after` (`count` + `period`) and `loaded_at_field`, and model `event_time`.

### Cited Findings
- **dbt-jsonschema purpose:** the repo describes itself as "dbt YAML validator using JSON Schema", for "live checking … Intellisense/autocomplete" in VS Code. Last commit 2026-09-11 [F] — [README](https://github.com/dbt-labs/dbt-jsonschema/blob/main/README.md).
- **Model contract:** `contract` has a single property, `enforced` [F] — [dbt_yml_files-latest.json](https://github.com/dbt-labs/dbt-jsonschema/blob/main/schemas/latest/dbt_yml_files-latest.json).
- **Freshness:** `freshness_definition` has `warn_after`/`error_after` (`freshness_rules`: required `count`, `period` ∈ day/hour/minute) and `filter`, alongside `loaded_at_field` [F] — [same file](https://github.com/dbt-labs/dbt-jsonschema/blob/main/schemas/latest/dbt_yml_files-latest.json).
- **`event_time`:** "The column that represents the actual moment the row's event happened. Contrast with … when it was loaded to the warehouse" [F] — same file.
- **dbt-core:** PyPI `dbt-core` 1.12.8 [F PyPI].

### Per-concern coverage (dbt, informative only)
| # | Class | Spec section | Label |
|---|---|---|---|
| 4 | Native in product docs (freshness thresholds), not an open spec | [dbt-jsonschema](https://github.com/dbt-labs/dbt-jsonschema/blob/main/schemas/latest/dbt_yml_files-latest.json) | F |
| 10 | Two-level consequence (warn/error) per freshness rule; no failure class | same | F |
| others | None | — | I |

### Inferences
- `warn_after`/`error_after` is the same two-threshold pattern ODCS quality rules already express. dbt adds nothing native [I].

### Gaps
- None material.

## Q5. Iceberg table spec v3/v4 and REST Catalog OpenAPI; Delta Sharing beyond the earlier verdict (concerns 6, 7, 9, 2)

### Takeaway
For table-format interfaces, Iceberg and Delta Sharing natively *carry* the provider's revision order and publication time, so they are good evidence sources:
- Iceberg: snapshot `sequence-number`, `timestamp-ms`, row-lineage `_row_id` / `_last_updated_sequence_number` (v3).
- Delta Sharing: `delta-table-version`, file `version`/`timestamp`, CDF `_commit_version`/`_commit_timestamp`/`_change_type`.

Delta Sharing also has a stable file `id` (concern 6 "same file") plus file `size` and stats (concern 2).

These are interface-protocol facts, not contract fields. The consumer contract still has to say which field it relies on (the concern-7 role mapping), and that stays in the org overlay. This refines the earlier verdict; it does not change it.

### Profiles
- **Iceberg table spec:** "Versions 1, 2 and 3 … are complete and adopted by the community. **Version 4 is under active development and has not been formally adopted.**" [F] — [spec.md#format-versioning](https://iceberg.apache.org/spec/#format-versioning). ASF governance; tooling: PyPI `pyiceberg` 0.12.0 (2026-09-01) [F].
- **Iceberg REST Catalog:** OpenAPI 3.1.1 document, `info.version: 0.0.1` [F] — [rest-catalog-open-api.yaml](https://github.com/apache/iceberg/blob/main/open-api/rest-catalog-open-api.yaml).
- **Delta Sharing protocol:** `PROTOCOL.md`, last changed 2026-11-23 (docs and CI only). Linux Foundation (Delta Lake) project. Tooling: PyPI `delta-sharing` 1.5.0 (2026-11-12) [F] — [PROTOCOL.md](https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md).

### Cited Findings
- **Iceberg snapshot fields:**
  - `sequence-number` is "A monotonically increasing long that tracks the order of changes to a table".
  - `timestamp-ms` is "A timestamp when the snapshot was created, used for garbage collection and table inspection".
  - v3 requires `first-row-id` and `added-rows`.
  - In v4, a snapshot's `timestamp-ms` "must be strictly greater than its parent snapshot's `timestamp-ms` on the same branch" [F] — [spec.md#snapshots](https://iceberg.apache.org/spec/#snapshots).
- **Iceberg row lineage (v3):**
  - `_row_id` is "a unique long identifier for every row within the table".
  - `_last_updated_sequence_number` is "the sequence number of the commit that last updated a row" [F] — [spec.md#row-lineage](https://iceberg.apache.org/spec/#row-lineage).
- **Iceberg snapshot `operation`:** values are append, replace, overwrite, delete. It is used "to skip processing certain snapshots" [F] — [spec.md#snapshots](https://iceberg.apache.org/spec/#snapshots). Earlier runs already examined the summary.
- **Iceberg manifest entries:** `record_count` and `file_size_in_bytes` are required per data file [F] — [spec.md#manifests](https://iceberg.apache.org/spec/#manifests).
- **Iceberg v4 (draft):** adds table `constraints` and `constraint-statuses` per snapshot [F] — [spec.md#constraints](https://iceberg.apache.org/spec/#constraints). Not adopted, so out of scope [I].
- **Iceberg REST loadTable:** supports `If-None-Match` with the table-metadata ETag and returns "304 Not Modified" [F] — [rest-catalog-open-api.yaml](https://github.com/apache/iceberg/blob/main/open-api/rest-catalog-open-api.yaml). This is standard RFC 9110 conditional-request semantics.
- **Delta Sharing File object:**
  - `id`: "The same file is guaranteed to have the same id across multiple requests. A client may cache the file content and use this id as a key".
  - `size` (required, bytes) and `stats` (numRecords, min/max, nullCount) [F].
  - `version` and `timestamp` ("unix timestamp corresponding to the table version of the file") [F].
  - `url` "may have different urls" across responses [F].
  - Source: [PROTOCOL.md#file](https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md#file).
- **Delta Sharing `fileidhash` header:** added 2026-05-21 (commit a03aae8). Values are `parquet` or `delta`. The server "must derive `id` deterministically from the file", but "the exact encoding is implementation-defined". The server must echo the header, and the client "should treat this as an error" if the echo is missing [F] — [PROTOCOL.md#file-id-hash-header](https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md#file-id-hash-header).
- **Delta Sharing Change Data Feed:** `_change_type` ∈ insert, update_preimage, update_postimage, delete; `_commit_version` = "The table version containing the change"; `_commit_timestamp` in milliseconds [F] — [PROTOCOL.md#read-change-data-feed-from-a-table](https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md#read-change-data-feed-from-a-table).
- **Delta Sharing table version:** returned in the `delta-table-version` response header. `startingTimestamp` resolves to "the earliest table version at or after the provided timestamp" [F] — [PROTOCOL.md#query-table-version](https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md#query-table-version).

### Per-concern coverage (as interface-native facts, for table/sharing interfaces only)
| # | Class | Spec section | Label |
|---|---|---|---|
| 2 | Native (evidence): Iceberg `file_size_in_bytes` + `record_count`; Delta Sharing `size` + `stats.numRecords`. No content digest in either | [Iceberg #manifests](https://iceberg.apache.org/spec/#manifests); [DS #file](https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md#file) | F |
| 6 | Native identity: Delta Sharing file `id` (stable, implementation-defined hash scheme); Iceberg `snapshot-id`, `_row_id`. Revision-vs-refusal: none (tables are append/overwrite by design) | [DS #file-id-hash-header](https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md#file-id-hash-header); [Iceberg #row-lineage](https://iceberg.apache.org/spec/#row-lineage) | F |
| 7 | Native: Iceberg `sequence-number` (order) + `timestamp-ms` (commit time, documented as for "garbage collection and table inspection"); Delta Sharing `version` + `timestamp`, `_commit_version`/`_commit_timestamp` | [Iceberg #snapshots](https://iceberg.apache.org/spec/#snapshots); [DS #read-change-data-feed-from-a-table](https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md#read-change-data-feed-from-a-table) | F |
| 9 | Native op type: Iceberg `operation` (append/overwrite/…), Delta CDF `_change_type`. "Population stated whole" stays custom | [Iceberg #snapshots](https://iceberg.apache.org/spec/#snapshots) | F |
| 1, 3, 4, 5, 8, 10, 11 | None | — | I |

### Inferences
- Iceberg `timestamp-ms` is a commit time, not a business publication time. A contract that maps "provider publication time" to it is an org decision. It belongs in the overlay's concern-7 role mapping, which should name these fields as standard values [I].
- ODCS v3.2.0 already has `iceberg` server type (RFC 0049); `delta` is RFC 0055, still open. Neither server object models snapshot or version semantics [F RFC index / I].

### Gaps
- Iceberg REST spec details (e.g., `LoadTableResult` metadata log, scan planning) were not read beyond the ETag behaviour.

## Q6. Parquet / Arrow file metadata as file-level evidence (concerns 2, 9)

### Takeaway
Parquet's footer gives a required `num_rows` and optional per-page CRC32. It has no whole-file digest and no field for publication time or identity. It is a reliable *evidence* source for row count (concerns 2 and 11) and for the "trailer record count" check (9) on Parquet drops. It adds nothing to the contract side.

### Cited Findings
- **`FileMetaData`:** has `required i64 num_rows`, `optional list<KeyValue> key_value_metadata` and `optional string created_by` [F] — [parquet.thrift L1422-L1454](https://github.com/apache/parquet-format/blob/master/src/main/thrift/parquet.thrift#L1422).
- **Page CRC:** `PageHeader.crc` (optional i32) is computed "on the serialization binary representation of the page … excluding the page header" [F] — [parquet.thrift L860-L871](https://github.com/apache/parquet-format/blob/master/src/main/thrift/parquet.thrift#L860). The README uses "the standard CRC32 algorithm" [F] — [README](https://github.com/apache/parquet-format/blob/master/README.md).
- **`null_count`:** "Readers MUST distinguish between null_count not being present and null_count == 0" [F] — [parquet.thrift L288-L291](https://github.com/apache/parquet-format/blob/master/src/main/thrift/parquet.thrift#L288).
- **Activity:** parquet-format `master` was last committed 2026-11-30 (dependency bumps only) [F].
- **Tooling:** PyPI `pyarrow` 26.0.1 (2026-11-03) reads `FileMetaData` [F PyPI; reading API I].

### Per-concern coverage
| # | Class | Spec section | Label |
|---|---|---|---|
| 2 | Native evidence: row count (`num_rows`), page CRC32; no file digest | [parquet.thrift#L1442](https://github.com/apache/parquet-format/blob/master/src/main/thrift/parquet.thrift#L1442) | F |
| 7 | Custom: `key_value_metadata` is free-form | [parquet.thrift#L1448](https://github.com/apache/parquet-format/blob/master/src/main/thrift/parquet.thrift#L1448) | F |
| 9 | Native evidence for "record count" on Parquet; no dialect needed | same | F |
| others | None | — | I |

### Inferences
- Use it as a check source referenced from the ODCS quality rule ("row count equals footer `num_rows`"). The result goes into OORS `measure.rowCount`. No new document type is needed [I].

### Gaps
- Arrow IPC file format metadata was not read; it is not needed for the interfaces listed.

## Q7. Schema languages and registries: is there an open spec for compatibility rules (concern 6 by analogy, schema evolution)?

### Takeaway
Yes, partly:
- **Avro 1.x "Schema Resolution"** is a normative open rule set for reader/writer compatibility, for Avro only.
- **CNCF xRegistry 1.0-rc4** defines a format-neutral `compatibility` attribute (`backward`, `backward_transitive`, `forward`, `forward_transitive`, `full`, `full_transitive`). Its Schema Registry extension requires that "Any breaking change MUST result in a new schema Resource". Exact per-format meaning is left to domain specs.
- Confluent and Apicurio modes are product documentation, not specs (not re-read here).

None of these addresses concern 6 itself ("different bytes under the same delivery identity: revision or refused"). They govern schema versions, not data deliveries. Their value is a standard vocabulary for the contract's own schema-evolution policy, which ODCS lacks.

### Cited Findings
- **xRegistry core `compatibility` attribute:**
  - "States that Versions of this Resource adhere to a certain compatibility rule" via `ancestorid`.
  - Enum: backward, backward_transitive, forward, forward_transitive, full, full_transitive.
  - "The exact meaning … might vary based on the `format` value … domain-specific specifications are expected to … define the exact meaning".
  - The server MUST NOT check compatibility when the attribute is absent [F] — [core/spec.md#compatibility-attribute](https://github.com/xregistry/spec/blob/main/core/spec.md#compatibility-attribute).
- **xRegistry status:** "xRegistry Service - Version 1.0-rc4", a release candidate. Last commit 2026-12-02 [F].
- **xRegistry governance:** it "was first developed under the CloudEvents" project; CNCF artwork is under `cncf/artwork/projects/xregistry` [F] — [README](https://github.com/xregistry/spec/blob/main/README.md).
- **xRegistry Schema Registry extension:** "Schema Registry Service - Version 1.0-rc4". "All Versions of a single schema MUST adhere to the rules defined by the `compatibility` attribute. Any breaking change MUST result in a new schema Resource being created" [F] — [schema/spec.md](https://github.com/xregistry/spec/blob/main/schema/spec.md).
- **xRegistry Python validator:** none on PyPI under `xregistry` [F, PyPI 404].
- **Avro Schema Resolution:**
  - "It is an error if the two schemas do not match", followed by an enumerated match and promotion list (int→long/float/double, etc.).
  - Parsing Canonical Form and fingerprints are defined [F] — [Avro spec#schema-resolution](https://avro.apache.org/docs/++version++/specification/#schema-resolution) (read from `apache/avro` main `doc/content/en/docs/++version++/Specification/_index.md`).
- **Protobuf / Confluent / Apicurio:** not re-read in this track [gap].

### Per-concern coverage
| # | Class | Spec section | Label |
|---|---|---|---|
| 6 | None for delivery revision. xRegistry/Avro govern schema versions only | [xRegistry core#compatibility-attribute](https://github.com/xregistry/spec/blob/main/core/spec.md#compatibility-attribute) | F/I |
| (contract evolution, not one of the 11) | Standardised values: xRegistry `compatibility` enum usable as the overlay's schema-evolution policy value | same | I |

### Inferences
- xRegistry is not yet a final 1.0. Adopt only its enum *values* by reference (like the FpML pattern in the verified report), not the registry API [I].

### Gaps
- Confluent Schema Registry and Apicurio compatibility docs and the Protobuf spec were not read first-hand; time was spent on xRegistry instead.
- Whether Apicurio implements xRegistry is unverified.

## Q8. Public examples (2024-2026) of consumer-side contracts combining ODCS with other standards

### Takeaway
No first-hand, maintainer-published consumer-side ODCS example for a third-party feed was found. The closest is a Martin Fowler-hosted article (2026-11-18), which states that consumer-driven contracts can reuse the ODCS structure but gives no example. It is [S].

### Cited Findings
- **Harrer and Wider, "Data Contracts" (2026-11-18):**
  - "a consumer can publish their own data contract, specifying their promises and expectations" and "we can use the exact same ODCS-defined structure to describe a consumer-driven contract".
  - Worked examples are provider-side, use `apiVersion: v3.2.0`, link ODCS to OpenAPI via `authoritativeDefinitions`, and show ODPS ports referencing ODCS contracts [S, article content via fetch summary] — [martinfowler.com/articles/data-contracts.html](https://martinfowler.com/articles/data-contracts.html).
- **odcr vendor entry (2026-11-30):** describes an ODCS v3 runtime that takes "freshness from slaProperties" and does "source-to-target reconciliation" for files and CDC. It is a tool claim, not an example contract [F entry text / S claim] — [vendors.md](https://github.com/bitol-io/open-data-contract-standard/blob/main/vendors.md).
- **Web search:** returned general ODCS material only (Bitol docs, DataHub/OpenMetadata ODCS import) [S] — e.g. [DataHub ODCS source](https://docs.datahub.com/docs/generated/ingestion/sources/odcs).

### Inferences
- The composition in the first report (ODCS + Table Schema/Dialect + OpenAPI/Arazzo + OORS + Data Package + overlay) still has no published precedent as a consumer-side set [I].

### Gaps
- The odcr repo (github.com/sulfibashy/odcr) was not read. Its handling of file drops and CDC might include a reconciliation schema worth checking later.

## Q9. Candidates worth adding / rejected and why

### Takeaway
No candidate in this track qualifies under the extended brief's test, which requires one of:
- (a) moving a concern to native or standardised extension;
- (b) replacing a `customProperties` entry;
- (c) removing overlap.

The recommended set is unchanged. Two by-reference value sources are worth naming in the overlay, in the same pattern as the FpML codes:
1. Iceberg/Delta Sharing field names as standard values for the concern-7 role mapping (and the concern-6 identity source) on table-format interfaces.
2. xRegistry `compatibility` values for the contract's schema-evolution policy.

Parquet `num_rows` is an evidence source for OORS, not a set member.

### Cited Findings (summary of verdicts; see Q1-Q8 for sources)
| Candidate | Version / date | Verdict | Reason |
|---|---|---|---|
| Bitol ODCS / ODPS / OORS / RFCs | ODCS v3.2.0 (dev 7c7597e 2026-11-17; main 67bc2b9 2026-12-02); ODPS v1.1.0; OORS v0.8.0 tag + v0.8.1 draft | **No change** | Window brought only a vendors.md line and RFC 0068 ODMS (mesh inventory) [F] |
| Open Data Mesh DPDS / DSAS | 1.0.0; last commit 2025-01-14 | **Reject** | Envelope with opaque `specification`+`definition` slots; overlaps Bitol ODPS; dormant; "expectations" are producer-side [F/I] |
| LF Open Data Product Specification | 4.2 final, 2026-10-26; SDK `open-data-products` 0.9.0 | **Reject** | SLA/DQ enums add nothing beyond ODCS SLA/quality; second product model; single-string checksum [F/I] |
| dbt contracts / sources | dbt-core 1.12.8; dbt-jsonschema (editor aid) | **Reject** | No normative open spec; freshness warn/error duplicates ODCS quality thresholds [F/I] |
| Iceberg spec v3 (+ REST OpenAPI) | v3 adopted, v4 draft; REST 0.0.1 | **Reference only (values)** | Native revision-order and commit-time fields for table interfaces; serves concern 7 role mapping and concern 6 identity as standard values; not a contract doc [F/I] |
| Delta Sharing protocol | PROTOCOL.md 2026-11-23; `fileidhash` since 2026-05-21 | **Reference only (values)** | Stable file `id`, `size`, `version`, `timestamp`, CDF columns; same use as Iceberg [F/I] |
| Parquet format | parquet.thrift (master 2026-11-30) | **Evidence source only** | `num_rows`, page CRC32 feed OORS measures; no contract-side fields [F/I] |
| xRegistry 1.0-rc4 (CNCF) | rc4, 2026-12-02 | **Reference only (values), watch** | Format-neutral compatibility enum; not final; no Python validator; concerns schema evolution, not concern 6 [F/I] |
| Avro spec Schema Resolution | Avro 1.x | **Reject for the set** | Normative but Avro-only; relevant only if a provider ships Avro [F/I] |

### Inferences
- Concern 6 "revision vs refusal" remains **none** after this sweep. Table formats sidestep it by versioning everything, and schema registries govern schemas, not deliveries [I].
- Concern 7 moves from "custom (role mapping)" to **"custom, with standardised values"** for Iceberg/Delta Sharing interfaces only. The key stays ours; the values are named spec fields [I].

### Gaps
- Confluent/Apicurio compatibility docs, Protobuf, the odcr repo and Bitol feature branches were not read (branch guard, time budget).
