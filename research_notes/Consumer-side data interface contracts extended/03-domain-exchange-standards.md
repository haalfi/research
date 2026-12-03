# Domain data-exchange standards: delivery semantics reusable in a consumer-side contract

Scope: delivery/transfer layers of mature domain standards (health, statistics, finance, reporting, transport, EDI).
Question per candidate: what does the delivery layer define natively, and can a generic consumer contract (ODCS + overlay) REFERENCE or REUSE it, or is it bound to its own payload?
Builds on the verified run (FpML calendars, BagIt, OCFL, DFDL, GTFS-RT incrementality, ISO 20022 `UpdTp`, SDMX `action`, RFC 5005). Those are not redone.

Labels: [F] spec text read first-hand this run; [S] secondary (implementer guide, mirror, third-party tool); [I] inference.
Access date for all sources: 2026-12-03.
Two coverage readings per claim:
- **Own payload**: class inside the standard's own messages.
- **Generic contract**: class for our ODCS-based contract that cites it. "Custom, with standardised values / referenceable semantics" is still the custom class: the key is ours, the meaning comes from the cited spec.

---

## Q1. HL7 FHIR Bulk Data Access: what do the manifest and polling flow define, and can a generic contract reuse them?

### Takeaway
FHIR Bulk Data defines a delivery manifest (`transactionTime`, per-file `url`/`type`/`count`, `deleted` and error files) and an HTTP polling contract (`Retry-After`, 429, exponential backoff). The 4.0.0 ballot (Aug 2026) adds `fileSize`, a versioned logical model (`manifestType`) and **Bulk Publish**: a static manifest that needs no FHIR server, with `updateCadence`, immutable file URLs and a snapshot-plus-increment "manifest chain". These are the most reusable delivery semantics found in this track. There is still no digest field and no JSON Schema, and `type`/`count` are defined in FHIR terms. So: reference its semantics; don't adopt the manifest as our generic catalogue format.

### Profile
- **Versions** [F, [package-list.json](https://hl7.org/fhir/uv/bulkdata/package-list.json)]:
  - 1.0.0 (2019-08-22), 2.0.0 STU2 (2021-11-26).
  - **3.0.0 STU3 (2025-12-11): current published version.**
  - 4.0.0-ballot STU4 (2026-08-07); CI build is "continuous build for version 4.0.0".
- **Governance** [F, publish box]: "published by HL7 International / FHIR Infrastructure". Trial-use (STU), balloted.
- **Cadence** [F, package list]: a new STU every 2–4 years with a ballot before each.
- **Validators**:
  - Manifest structure is a FHIR **logical model** `StructureDefinition/BulkDataManifest` (version 4.0.0-ballot, kind `logical`) [F, [JSON](https://hl7.org/fhir/uv/bulkdata/4.0.0-202609-ballot/StructureDefinition-BulkDataManifest.json)]. STU3 defines the manifest only as a field table; it has no `manifestType` and no logical model [F, STU3 page].
  - No JSON Schema for the manifest was found on the pages read [F absence on pages read; the full IG was not searched].
  - Python: `fhir.resources` 8.4.0 (2026-11-30) and `fhirpy` 2.3.3 (2026-11-21) exist [F PyPI]. Whether either validates the IG logical model was not checked [I: unlikely; logical models are normally validated with the HL7 Java validator].
- **Adoption**: not verified this run (gap).

### Cited Findings (STU3 3.0.0 unless marked "4.0 ballot")
- `_since`: "Resources will be included in the response if their state has changed after the supplied time"; `_until` is the mirror image. Servers without a last-updated time "MAY include these resources … irrespective of the `_since` value" [F]. — [export.html#query-parameters](https://hl7.org/fhir/uv/bulkdata/en/export.html#query-parameters)
- Incremental pattern: the client "retains the `transactionTime` value from the response" and uses it as the next `_since` [F]. — [same page](https://hl7.org/fhir/uv/bulkdata/en/export.html#query-parameters)
- `transactionTime` (required, FHIR instant): "the server's time when the query is run. The response SHOULD NOT include any resources modified after this instant, and SHALL include any matching resources modified up to and including this instant" [F]. — [#response---output-manifest](https://hl7.org/fhir/uv/bulkdata/en/export.html#response---output-manifest)
- `output[]`: `url` SHALL be populated; `type` is "the FHIR resource type that is contained in the file"; `count` (optional) is "the number of resources in the file" [F]. — same anchor
- 4.0 ballot adds:
  - `output[].fileSize` / `deleted[].fileSize` / `outcome[].fileSize`: "The size of the file in bytes" [F];
  - `outputFormat` (MIME type, default `application/fhir+ndjson`) [F];
  - `manifestType` (canonical of the logical model; "will be mandatory in a future release") [F];
  - the `error` array is renamed `outcome`, with `countSeverity` (count of issues per severity: fatal, error, warning, information, success) [F CI build and ballot logical model];
  - The STU3 `request` field ("may be removed in a future version") is absent from the 4.0 ballot logical model [F].
  — [4.0 ballot export](https://hl7.org/fhir/uv/bulkdata/4.0.0-202609-ballot/en/export.html), [logical model](https://hl7.org/fhir/uv/bulkdata/4.0.0-202609-ballot/StructureDefinition-BulkDataManifest.json)
- **No digest/checksum field** exists in the STU3 table, the 4.0 ballot logical model or the CI build [F, grep for checksum/hash/digest]. Custom data goes in `extension` (STU3: a reserved JSON object; 4.0: "standard FHIR Extension representation") [F].
- `deleted[]`: when `_since` is supplied it SHOULD list files of transaction Bundles with `request.method` = `DELETE`. "Resources that appear in the 'deleted' section … SHALL NOT appear in the 'output' section" [F]. — [#response---output-manifest](https://hl7.org/fhir/uv/bulkdata/en/export.html#response---output-manifest)
- Error files: "Even if some of the requested resources cannot successfully be exported, the overall export operation MAY still succeed", and then the `error` array SHALL list NDJSON OperationOutcome files [F]. — [#response---error-status-1](https://hl7.org/fhir/uv/bulkdata/en/export.html#response---error-status-1)
- Polling and retry [F]. — [#bulk-data-status-request](https://hl7.org/fhir/uv/bulkdata/en/export.html#bulk-data-status-request)
  - "Clients SHOULD follow an exponential backoff approach when polling for status."
  - The server SHOULD send `Retry-After` (seconds or http-date) and SHOULD answer too-frequent polling with 429.
  - It SHOULD use a "transient code from the IssueType valueset … to indicate to the client that it should retry".
  - `X-Progress` is free text under 100 characters ("format … at the server's discretion").
  - No maximum retry count is defined [F, absence].
- Partial manifests (`allowPartialManifests`): "the server SHALL NOT alter a manifest when it is returned in subsequent requests" (except adding a `link` or refreshing expired URLs). "The output files referenced in the manifest SHALL NOT be altered once they have been included in a manifest" [F]. — [#response---in-progress-status](https://hl7.org/fhir/uv/bulkdata/en/export.html#response---in-progress-status)
- `requiresAccessToken`: when `false`, output URLs "SHALL be dereferenceable directly (a 'capability URL')" and follow bearer-token expiry rules. Files may sit on "Amazon S3 bucket URLs" [F]. — [#bulk-data-output-file-request](https://hl7.org/fhir/uv/bulkdata/en/export.html#bulk-data-output-file-request)
- **Bulk Publish (4.0 ballot only)** [F]. — [publish.html#response---manifest](https://hl7.org/fhir/uv/bulkdata/4.0.0-202609-ballot/en/publish.html#response---manifest)
  - "does not require a FHIR server implementation … a simple HTTP server that returns a Bulk Publish manifest … at a path that ends in `/$bulk-publish`".
  - `updateCadence`: "ISO 8601 duration indicating the typical rate at which the Data Provider expects the manifest … to change. … Data Consumers SHOULD use this value to choose a polling interval".
  - "File URLs SHALL NOT be reused between updates unless their contents have remained the same". "For a given file URL, file contents are immutable: if the content changes, the Data Provider SHALL publish it at a new URL."
  - Manifest `ETag` "SHALL change when the manifest body changes"; conditional GET returns 304.
  - Processing order: output files "in array order", then deletions; "When the same resource type and logical id appear more than once, the Data Consumer SHALL keep the latest version by manifest order".
  - Manifest chain:
    - a `next` link of `#pending` announces increments;
    - `#closed` means the consumer "should reset their dataset to a new snapshot";
    - the root manifest "SHOULD periodically" be refreshed as a snapshot.
  - On 5xx: "back off and retry using exponential backoff bounded by the `updateCadence`".

### Per-concern table
| # | What it defines | Own payload | Generic contract | Spec URL | Label |
|---|---|---|---|---|---|
| 2 | Per-file `count`; `fileSize` (4.0 ballot); no digest | Native (logical model) | Custom, with referenceable semantics (count, size); digest still custom/BagIt | [STU3 manifest](https://hl7.org/fhir/uv/bulkdata/en/export.html#response---output-manifest), [4.0 LM](https://hl7.org/fhir/uv/bulkdata/4.0.0-202609-ballot/StructureDefinition-BulkDataManifest.json) | F |
| 3 | `_since`/`_until` delta request; `updateCadence` sets the polling interval (ballot) | Native | Custom, with referenceable semantics | [#query-parameters](https://hl7.org/fhir/uv/bulkdata/en/export.html#query-parameters), [publish](https://hl7.org/fhir/uv/bulkdata/4.0.0-202609-ballot/en/publish.html#response---manifest) | F |
| 4 | `updateCadence` (duration only; no deadline, no calendar) | Native, partial | Custom (cadence value is ISO 8601 duration) | [publish](https://hl7.org/fhir/uv/bulkdata/4.0.0-202609-ballot/en/publish.html#response---manifest) | F |
| 5 | Exponential backoff, `Retry-After`, 429, transient IssueType; no retry limit | Native (HTTP behaviour) | Custom, with referenceable semantics; limit stays custom | [#bulk-data-status-request](https://hl7.org/fhir/uv/bulkdata/en/export.html#bulk-data-status-request) | F |
| 6 | Identity = file URL; contents at a URL immutable; changed content must get a new URL; manifest immutable once returned | Native | **Custom, with referenceable semantics** (a stated "same identity, different bytes = provider violation" rule) | [publish](https://hl7.org/fhir/uv/bulkdata/4.0.0-202609-ballot/en/publish.html#response---manifest), [#response---in-progress-status](https://hl7.org/fhir/uv/bulkdata/en/export.html#response---in-progress-status) | F |
| 7 | `transactionTime` = inclusive data cut-off; ordering "latest version by manifest order"; ETag | Native | Custom, with referenceable semantics | [#response---output-manifest](https://hl7.org/fhir/uv/bulkdata/en/export.html#response---output-manifest) | F |
| 8 | Capability URLs (`requiresAccessToken=false`) are bearer secrets with expiry | Native (marker only) | None for redaction action; the spec only tells us which received field is secret-bearing | [#bulk-data-output-file-request](https://hl7.org/fhir/uv/bulkdata/en/export.html#bulk-data-output-file-request) | F / I |
| 9 | `output`/`deleted`/`outcome` split; snapshot root + incremental chain, `#closed` = reset to snapshot; delta by request | Native | Custom, with referenceable semantics (complements RFC 5005 `fh:complete`) | [publish](https://hl7.org/fhir/uv/bulkdata/4.0.0-202609-ballot/en/publish.html#response---manifest) | F |
| 10 | OperationOutcome severities; `countSeverity` (ballot); transient vs non-transient error | Native | Custom, partial (retryable vs not; no fault side) | [#response---error-status-1](https://hl7.org/fhir/uv/bulkdata/en/export.html#response---error-status-1) | F |
| 11 | Manifest as provider-side record of what was offered | Native (provider record) | Custom; can be archived as evidence input, not as our run record | — | I |
| 1 | None for contract versions (`transactionTime` is data knowledge time) | — | None | — | F / I |

### Inferences
- **Manifest as generic catalogue/evidence format for non-FHIR feeds: no** [I].
  - `type` is "the FHIR resource type", `count` counts "resources", and the format defaults to FHIR NDJSON. There is no digest and no JSON Schema; validation goes through a FHIR logical model.
  - The Data Package v2 manifest from the earlier run fits better.
  - Worth borrowing: the **semantics** of `transactionTime`, `updateCadence`, `#pending`/`#closed`, and the URL-immutability rule. Cite them in overlay definitions.
- The Bulk Publish URL-immutability rule is the first published spec text found that **forbids** different bytes under one delivery identity. It gives concern 6 "refuse" a citable basis. It is a provider-side obligation, and only in a ballot [I].
- If a provider *is* a FHIR Bulk server, the manifest is native evidence for concerns 2, 7 and 9, and our overlay can just point at its fields [I].

### Gaps
- 4.0.0 is a ballot (2026-08-07). Final text and dates are unknown. `fileSize`, `manifestType` and Bulk Publish could change.
- The `BulkPublishManifest` StructureDefinition was referenced on the page but not fetched.
- Adoption figures (e.g. regulatory use) were not verified this run.
- No Python validator for the logical models was confirmed.

---

## Q2. SDMX 3.x beyond `action`: structure, constraints, registry, calendars, embargo

### Takeaway
SDMX defines precise, reusable **request** semantics: `updatedAfter` (deltas), `includeHistory` (all versions) and `asOf` (time travel on transactional time). It also defines **data-level** validity (`validFrom`/`validTo`), message `Prepared`/`Extracted` times, `EmbargoDate`, and registrations with a last-updated timestamp. It has no release calendar, deadline, digest or retry semantics in 3.1. Everything is bound to SDMX messages. A generic contract can cite the definitions; it cannot reuse the structures.

### Profile
- **Versions** [F, READMEs]:
  - SDMX-ML **3.1** ("current release version"; repo last commit 2025-05-16).
  - SDMX-JSON **2.1.0** (schemas published at `json.sdmx.org`; data schema `$id` https://json.sdmx.org/2.1/sdmx-json-data-schema.json, draft 2019-09).
  - SDMX-REST API **2.2.2** (OpenAPI `info.version`, repo last commit 2025-09-26).
- **Governance**: SDMX Technical Working Group repos (`sdmx-twg`) [F repo names]. Sponsor list not re-verified this run.
- **Validators**: published JSON Schemas (data, structure, metadata) and XSDs [F]. Python: `sdmx1` 2.28.0 (2026-10-18) and `pysdmx` 1.23.0 (2026-11-20) [F PyPI].

### Cited Findings
- `updatedAfter`: "the returned message should only include the latest version of what has changed in the database since that point in time (updates and revisions)" [F]. — [sdmx-rest doc/data.md](https://raw.githubusercontent.com/sdmx-twg/sdmx-rest/master/doc/data.md)
- `includeHistory`: "retrieving previous versions of the data, as they were disseminated in the past"; datasets then carry `validFromDate`/`validToDate` [F]. — same
- `asOf`: "Retrieve the data as they were at the specified point in time (aka time travel)". "By default, the REST API interprets the timestamps used by `includeHistory` and `asOf` as the **transactional time** — the moment when the data was loaded into the database", although systems may backload with publication dates [F]. — same
- Conditional GET: `If-Modified-Since`/`If-None-Match` give 200 or 304 as the less efficient alternative [F]. — same
- SDMX-JSON dataset: `validFrom`/`validTo` mean "the inclusive start/end time indicating the validity of the information in the data". `publicationPeriod` is "the period of publication of the data in terms of whatever provisioning agreements might be in force (i.e., '2005-Q1' …)". Also `reportingBegin`/`reportingEnd` [F]. — [field guide](https://raw.githubusercontent.com/sdmx-twg/sdmx-json/master/data-message/docs/1-sdmx-json-field-guide.md)
- SDMX-JSON `meta.prepared`: "when the message was prepared". `meta.test`: "for test purposes or not" [F]. All datasets in one message "have always to be treated as ACID transaction … processed in the order of appearance" [F]. — same
- SDMX-ML 3.1 header [F]. — [SDMXMessage.xsd](https://raw.githubusercontent.com/sdmx-twg/sdmx-ml/master/schemas/SDMXMessage.xsd)
  - `ID` "assigned by the sender";
  - `Prepared`;
  - `Extracted` "time-stamp from the system rendering the data";
  - `DataSetID`;
  - `ReportingBegin`/`End`;
  - **`EmbargoDate` "holds a time period before which the data included in this message is not available"**.
- `DataConstraint` "specifies the allowed content for a set of data". A `ProvisionAgreement` is "an agreement for a data provider to report data against a flow". The ProvisionAgreement XSD only has `DataProvider`, `Dataflow`, `Metadataflow`, `MetadataProvider`, `Target`; **no timing, cadence or deadline** [F]. — [SDMXStructureConstraint.xsd / SDMXStructureProvisionAgreement.xsd](https://raw.githubusercontent.com/sdmx-twg/sdmx-ml/master/schemas/SDMXStructureProvisionAgreement.xsd)
- Data Registration: "defines the Data Source for a Provision Agreement along with a last updated timestamp and a unique identifier"; it can be queried with `updatedAfter`/`updatedBefore` [F]. — [doc/registration.md](https://raw.githubusercontent.com/sdmx-twg/sdmx-rest/master/doc/registration.md)
- No `ReleaseCalendar`, `Periodicity` or `Tolerance` exists in the SDMX-ML 3.1 XSDs, and "releaseCalendar" occurs nowhere in the SDMX-JSON or SDMX-REST docs [F, grep]. This confirms the verified run's "removed in 3.0".

### Per-concern table
| # | What it defines | Own payload | Generic contract | Spec URL | Label |
|---|---|---|---|---|---|
| 1 | `validFrom`/`validTo` (data validity); `asOf` on transactional time | Native (data level) | Custom, with referenceable semantics (bitemporal vocabulary, not contract versions) | [data.md](https://raw.githubusercontent.com/sdmx-twg/sdmx-rest/master/doc/data.md), [field guide](https://raw.githubusercontent.com/sdmx-twg/sdmx-json/master/data-message/docs/1-sdmx-json-field-guide.md) | F |
| 3 | `updatedAfter`, `includeHistory`, `asOf`, conditional GET | Native (REST) | Custom, with referenceable semantics | [data.md](https://raw.githubusercontent.com/sdmx-twg/sdmx-rest/master/doc/data.md) | F |
| 4 | `EmbargoDate` (earliest availability); `publicationPeriod`; no calendar | Native, partial | Custom, with referenceable semantics (embargo only) | [SDMXMessage.xsd](https://raw.githubusercontent.com/sdmx-twg/sdmx-ml/master/schemas/SDMXMessage.xsd) | F |
| 6 | Header `ID` assigned by sender; registration unique id | Native | Custom | same | F |
| 7 | `Prepared`, `Extracted`; registration last-updated | Native | Custom, with referenceable semantics | same | F |
| 9 | `DataConstraint` allowed content; ACID multi-dataset message; actions | Native | Custom (constraint is SDMX-structure-bound) | [field guide](https://raw.githubusercontent.com/sdmx-twg/sdmx-json/master/data-message/docs/1-sdmx-json-field-guide.md) | F |
| 2, 5, 8, 10, 11 | None found in delivery layer | None | None | REST docs, XSDs grepped | F |

### Inferences
- SDMX's `asOf` + `validFrom` pair is the clearest published bitemporal **query** vocabulary in a mature exchange standard. It can define the meaning of overlay fields (transaction vs valid time). It does not version contracts [I].
- `EmbargoDate` is a reusable concept for concern 4: "not available before". It is the inverse of a deadline [I].

### Gaps
- SDMX 3.1 Information Model PDF (Section 2) was not read. Registry and constraint semantics come from XSD documentation strings only.

---

## Q3. DDI-CDI 1.0 and DDI Lifecycle: physical description, sentinel values, overlap with Table Dialect/Schema

### Takeaway
DDI-CDI 1.0 (2025, CC BY 4.0) has a CSV dialect class, `PhysicalSegmentLayout`, copied almost one-to-one from CSVW/Frictionless. Its value-level `ValueMapping` has a **single** `nullSequence` and a `defaultValue` for empty strings. Its distinctive idea is the **substantive vs sentinel value domain** split: typed missing codes such as "-9 refused, -8 don't know". It has no trailer/footer property and no JSON Schema; encodings are UCMIS XMI, XSD, JSON-LD and OWL. DDI Lifecycle 3.3 adds file-level `DataFingerprint` (hash) and `OverallRecordCount`/`CaseQuantity` in XSD. Reject as documents; borrow the sentinel concept.

### Profile
- **DDI-CDI 1.0** [F, [landing page](https://ddialliance.org/ddi-cdi_v1.0), spec PDF]:
  - "Version 1.0 Release", "© 2025 DDI Alliance", CC BY 4.0.
  - First release of the product. The DDI suite is published as ISO/PAS 25955:2026 [F landing page banner].
- **Encodings in the download package** [F, [ddi-cdi-1.0.zip](https://ddialliance.org/Specification/DDI-CDI/1.0/ddi-cdi-1.0.zip)]:
  - `build/encoding/{json-ld, ontology (TTL), xmi, xml-schema (ddi-cdi.xsd)}`;
  - **no JSON Schema**.
- **Python**: no PyPI package named `ddi-cdi` [F PyPI 404]; other names not searched.
- **Adoption**: not verified.

### Cited Findings
- `PhysicalSegmentLayout` attributes [F, field-level docs in package `…/FormatDescription/PhysicalSegmentLayout.rst.txt`; online: [field-level documentation](https://docs.ddialliance.org/DDI-CDI/1.0/model/FieldLevelDocumentation/)]:
  - `isDelimited` (1..1), `isFixedWidth` (1..1), `delimiter`, `hasHeader`, `headerRowCount`, `commentPrefix`;
  - `escapeCharacter`, `quoteCharacter`, `lineTerminator` (0..*, default [CRLF, LF]), `encoding`;
  - `skipRows`, `skipBlankRows`, `skipDataColumns`, `skipInitialSpace`, `trim`, `treatConsecutiveDelimitersAsOne`;
  - `nullSequence`, `arrayBase`, `tableDirection`, `textDirection`;
  - each description quotes the W3C Tabular Metadata 5.9 Dialect and/or Frictionless CSV Dialect.
  - **There is no footer, trailer or skip-footer property** [F, absence].
- `ValueMapping` [F]:
  - "Physical characteristics for the value of an instance variable stored in a data point".
  - Notes: "A missing value might be written as '.', 'NA', '.R' or as 'R'".
  - Attributes: `nullSequence` (String, **0..1**), `defaultValue` ("value to substitute for an empty string", from CSVW `default`), `isRequired`, `format`, `length`, `numberPattern`, separators.
- `SentinelValueDomain` [F]:
  - Example: "Missing categories expressed as codes: -9, refused; -8, Don't Know".
  - "Sentinel values are defined in ISO 11404 as 'element of a value space that is not completely consistent with a datatype's properties…'"; they "are used for processing, not to describe subject matter".
  - `SubstantiveValueDomain`: "In DDI-CDI the value domain for a variable is separated into 'substantive' and 'sentinel' values".
- **DDI Lifecycle 3.3** `physicalinstance.xsd` [F, [XSD](https://ddialliance.org/Specification/DDI-Lifecycle/3.3/XMLSchema/physicalinstance.xsd)]:
  - `DataFingerprint` "Allows for assigning a hash value (digital fingerprint) to the data or data file", with `AlgorithmSpecification`.
  - `GrossFileStructure/CaseQuantity` "Number of cases or observations in the data file" and `OverallRecordCount`. Both carry the caution "Conflict between checksums and the items being counted can cause problems with warning flags during processing".

### Per-concern table
| # | What it defines | Own payload | Generic contract | Spec URL | Label |
|---|---|---|---|---|---|
| 9 (dialect) | CSVW-derived dialect incl. fixed-width flag | Native (UML/XSD/RDF) | Not better than Table Dialect v2: overlapping, no JSON Schema | PhysicalSegmentLayout (package) | F / I |
| 9 (tokens) | `nullSequence` single string; `defaultValue` for empty; **typed sentinel codes** | Native | Custom, with referenceable semantics (sentinel/substantive split, ISO 11404) | ValueMapping, SentinelValueDomain (package) | F |
| 9 (trailer) | None | None | None | PhysicalSegmentLayout attribute list | F |
| 2 / 9 | DDI-L `DataFingerprint` hash, `OverallRecordCount` declared about a file | Native (XSD) | Custom, with referenceable semantics; duplicates BagIt / Data Package | [physicalinstance.xsd](https://ddialliance.org/Specification/DDI-Lifecycle/3.3/XMLSchema/physicalinstance.xsd) | F |
| others | Not in delivery scope | — | — | — | — |

### Inferences
- **Overlap**: DDI-CDI's physical layer re-expresses CSVW/Frictionless dialect properties. It adds nothing for our concern 9 beyond the sentinel concept, and loses on the "JSON-Schema-validated" ordering [I].
- **Absent vs explicitly empty**: DDI-CDI separates null (`nullSequence`, one token) from empty-string substitution (`defaultValue`) and from typed sentinels. That three-way split is citable for overlay token labels. Table Schema `missingValues` objects remain the validated carrier [I].

### Gaps
- DDI Codebook 2.5 (`catgry missing`, `invalrng`) was not read this run.
- XSD/JSON-LD validation tooling in Python was not found.

---

## Q4. FINOS CDM: anything beyond the FpML finding? (brief)

### Takeaway
No. CDM's business-day types are the FpML ones (verified run, B7). They live inside the product model (`EconomicTerms.dateAdjustments: BusinessDayAdjustments`). A Python distribution exists. There is nothing new to reference outside derivatives.

### Cited Findings
- CDM product model: `type EconomicTerms: … dateAdjustments BusinessDayAdjustments (0..1)`; `calculationPeriodDatesAdjustments BusinessDayAdjustments (0..1)` [F]. — [cdm.finos.org/docs/product-model](https://cdm.finos.org/docs/product-model)
- PyPI `finos-cdm` 7.12.0, uploaded 2026-11-27 [F PyPI]. — [PyPI](https://pypi.org/project/finos-cdm/)

### Inferences
- Reference FpML coding-scheme URIs directly (as the verified run recommends). Pulling in CDM adds a Rosetta model for no new semantics [I].

### Gaps
- None material.

---

## Q5. ISO 20022 Business Application Header (head.001) and group headers

### Takeaway
The BAH natively separates **identity** (`BizMsgIdr`), **creation time** (`CreDt`), **sighting class** (`CpyDplct`: COPY / DUPL / CODU), **possible resend** (`PssblDplct`, with explicit idempotence guidance) and **links to the original** (`Rltd`, mandatory when `CpyDplct` is present). This is the closest published vocabulary for concern 6 "what counts as a new sighting". Group headers carry `NbOfTxs`/`CtrlSum` control totals. The structure is first-hand from iso20022.org XSDs; definitions come from implementer guides. A generic contract can reuse the code values (custom, with standardised values), not the header.

### Profile
- `head.001.001.04` XSD, "Generated by Standards Editor on 2024 Mar 18", namespace `urn:iso:std:iso:20022:tech:xsd:head.001.001.04` [F]. — [XSD](https://www.iso20022.org/sites/default/files/documents/messages/head/schemas/head.001.001.04.xsd)
- iso20022.org HTML/repository pages returned 403 (unreachable). The XSDs under `/sites/default/files/` returned 200 [F].
- **Python**: `pyiso20022` 1.6.2 (2026-01-20) ships head.001.001.01–04 bindings [F sdist listing]; `sepaxml` 2.7.0 [F PyPI]. (PyPI `iso20022` is a slopsquatting placeholder, F.)

### Cited Findings
- `BusinessApplicationHeaderV04` elements [F XSD]:
  - `BizMsgIdr` (Max35Text, 1..1), `MsgDefIdr` (1..1), `BizSvc`, `MktPrctc`;
  - `CreDt` (ISODateTime, 1..1), `BizPrcgDt`;
  - `CpyDplct` (CopyDuplicate1Code, 0..1), `PssblDplct` (YesNoIndicator, 0..1);
  - `Prty`, `Sgntr`, `Rltd` (0..*);
  - `CopyDuplicate1Code` = {CODU, COPY, DUPL}.
- Definitions [S, Payments Canada Lynx usage guideline for head.001.001.02, "generated by MyStandards", 27 Feb 2025]. — [Lynx BAH PDF](https://www.payments.ca/sites/default/files/lynx_business_application_header_head.001.pdf)
  - `BusinessMessageIdentifier`: "Unambiguously identifies the Business Message to the MessagingEndpoint that has created the Business Message."
  - `CopyDuplicate`: "Indicates whether the message is a Copy, a Duplicate or a copy of a duplicate of a previously sent ISO 20022 Message."
  - Codes:
    - COPY "Message is being sent as a copy to a party other than the account owner, for information purposes."
    - DUPL "Message is for information/confirmation purposes. It is a duplicate of a message previously sent."
    - CODU is both.
  - `PossibleDuplicate`: "If the receiving MessagingEndpoint did not receive the original, then this Business Message should be processed as if it were the original. If the receiving MessagingEndpoint did receive the original, then it should perform necessary actions to avoid processing this Business Message again. This will guarantee business idempotent behaviour. NOTE: this is named 'PossResend' in FIX - this is an application level resend not a network level re-transmission."
  - Rule R1 `RelatedPresentWhenCopyDupl`: "If CopyDuplicate is present, then Related MUST be present."
- Iberclear head.001 guide repeats the COPY/CODU/DUPL definitions [S]. — [Iberclear PDF](https://www.iberclear.es/docs/docsSubidos/Head-001_EN.pdf)
- `pain.001.001.12` `GroupHeader114` [F XSD structure]: `MsgId`, `CreDtTm`, `NbOfTxs` (Max15NumericText, **required**), `CtrlSum` (DecimalNumber, optional). — [XSD](https://www.iso20022.org/sites/default/files/documents/messages/pain/schemas/pain.001.001.12.xsd). Definition text: unreachable (repository 403).

### Per-concern table
| # | What it defines | Own payload | Generic contract | Spec URL | Label |
|---|---|---|---|---|---|
| 6 (identity) | `BizMsgIdr` unique per creating endpoint | Native | Custom, with referenceable semantics | [head.001.001.04.xsd](https://www.iso20022.org/sites/default/files/documents/messages/head/schemas/head.001.001.04.xsd) | F (struct) / S (def) |
| 6 (sighting) | COPY / DUPL / CODU + `PssblDplct` + `Rltd` to original | Native | **Custom, with standardised values** (enum taken from CopyDuplicate1Code + PossibleDuplicate) | same; [Lynx](https://www.payments.ca/sites/default/files/lynx_business_application_header_head.001.pdf) | F / S |
| 6 (revision vs refusal) | Not defined (duplicate = same business message; no different-bytes rule) | None | None | same | S / I |
| 7 | `CreDt` creation time; `BizPrcgDt` | Native | Custom, with referenceable semantics | same | F / S |
| 9 | `NbOfTxs` (required), `CtrlSum` in group headers | Native | Custom, with referenceable semantics (already [S] in verified B9; structure now [F]) | [pain.001.001.12.xsd](https://www.iso20022.org/sites/default/files/documents/messages/pain/schemas/pain.001.001.12.xsd) | F (struct) |

### Inferences
- An overlay `sightingClass` enum {original, duplicate, possibleDuplicate, copy} can cite CopyDuplicate1Code and PossibleDuplicate. The FIX `PossResend` note shows the concept is shared across finance standards [I].
- The BAH's idempotence instruction ("process as original if not received; otherwise avoid reprocessing") is a citable consumer rule for re-sightings [I].

### Gaps
- Official ISO 20022 repository definitions (iso20022.org pages) are unreachable (403). Definitions rest on MyStandards-generated implementer guides [S].

---

## Q6. XBRL Open Information Model / xBRL-CSV: is its metadata a reusable CSV contract format?

### Takeaway
xBRL-CSV (REC 2021-10-13, errata 2023-04-19) is a JSON metadata file plus CSV tables. It natively defines three things we need:
- which files a report carries, and whether each is required (`tables.*.optional`);
- a fixed RFC 4180-based dialect;
- **explicit special values**: empty cell = no value, `#empty` = empty string, `#nil` = nil, `#none` = explicit no-value for dimensions.

But every non-empty cell must map to an XBRL fact or be a declared comment column, so it is not usable for arbitrary CSV without an XBRL taxonomy. Reuse the token semantics by reference; don't adopt the format.

### Profile
- Recommendation 13 October 2021 with errata corrections to 19 April 2023; XBRL International [F]. — [spec](https://www.xbrl.org/Specification/xbrl-csv/REC-2021-10-13+errata-2023-04-19/xbrl-csv-REC-2021-10-13+corrected-errata-2023-04-19.html)
- **Validation**: by conformant processors with defined error codes (`xbrlce:*`); JSON metadata types are defined in prose as "a combination of JSON primitive types … and an optional XML Schema built-in simple type" [F]. No JSON Schema is referenced in the spec [F, absence].
- **Python**: Arelle, `arelle-release` 2.47.6 (2026-11-30) [F PyPI]. Its xBRL-CSV support was not verified [gap].

### Cited Findings
- "An xBRL-CSV report is a CSV-based representation of a XBRL report, consisting of a JSON metadata file and zero or more CSV data tables" [F]. — §1 / §3
- `tables` object: `url` (required); `optional`: "If false, the file specified MUST exist (`xbrlce:missingRequiredCSVFile`)", default false [F]. — §3.1.11
- §3.2.1 file format [F]:
  - "CSV files MUST follow the format defined in RFC 4180" with modifications: any of CR, LF or CRLF; "MUST be encoded using UTF-8"; tab allowed;
  - delimiter fixed (COMMA %x2C);
  - "The first row in a table is the header row" (§3.2.2);
  - "all columns are optional" (§3.2.2).
- §3.2.3–3.2.4 [F]:
  - "A cell has a value if it … has a literal value of anything other than the empty string."
  - "#empty represents an empty string value. #nil represents the nil value. #none specifies an explicit no-value in the case of a dimension value". `##` escapes a leading `#`; any other `#…` value is an error (`xbrlce:unknownSpecialValue`).
  - Appendix A summarises the values per context.
- §3.2.5: "Every non-empty cell in a CSV data table MUST make a contribution to the report model unless it is in a comment column (`xbrlce:unmappedCellValue`)" [F].
- Report and table `parameters` and `parameterURL` (a CSV of parameters) supply values referenced from columns. `documentInfo/final` blocks extension of named properties [F]. — §3.1.12–3.1.13, §3.1.5.5

### Per-concern table
| # | What it defines | Own payload | Generic contract | Spec URL | Label |
|---|---|---|---|---|---|
| 9 (files carried) | Tables with required/optional existence | Native | Custom, with referenceable semantics | §3.1.11 (spec URL above) | F |
| 9 (dialect) | Fixed RFC 4180 variant, UTF-8, header row | Native (fixed) | Already covered by Table Dialect v2 | §3.2.1 | F |
| 9 (absent vs empty) | Empty cell = no value; `#empty`, `#nil`, `#none` with escaping | Native | **Custom, with referenceable semantics** (cite §3.2.4 for token meanings; carry tokens in Table Schema `missingValues`) | §3.2.4, App. A | F |
| 9 (trailer), 2, 6, 7 | None | None | None | spec searched | F |

### Inferences
- Compared with Table Schema/CSVW, xBRL-CSV is the only spec read that gives **distinct tokens** for "empty string" vs "null" vs "no value", with an escape rule. Table Schema `missingValues` can hold the tokens; xBRL-CSV §3.2.4 can define them [I].
- As a contract format it fails the "generic" test (XBRL concept mapping is mandatory) and has no JSON Schema [I].

### Gaps
- Whether XBRL International publishes a JSON Schema for xBRL-CSV metadata, or an xBRL-CSV 2.0 draft, was not checked.

---

## Q7. Transport feeds: GTFS Schedule `feed_info.txt`, SIRI, NeTEx, DATEX II (short)

### Takeaway
Transport standards give several small, citable definitions:
- GTFS `feed_start_date`/`feed_end_date` (a dataset's "complete and reliable" coverage window), `feed_version`, and the publishing practices "single file at a stable location", "valid for at least the next 7 days" and "correctly report the file modification date";
- SIRI `ValidUntil` ("end of data horizon"), `ShortestPossibleCycle`, `RecordedAtTime` must be the origin's timestamp, and `IncrementalUpdates`;
- NeTEx `PublicationRefreshInterval` and the `modification` enum (new / revise / delete / unchanged / delta);
- DATEX II `updateMethod` with a `snapshot` value.

All are bound to their payloads.

### Profile
- **GTFS Schedule**:
  - Reference maintained in `google/transit` (last commit 2026-11-24) with `revision-history.md` [F].
  - Python: `gtfs-kit` 14.3.0 (2026-12-01), `partridge` 1.1.2; `gtfs-realtime-bindings` 3.0.0 [F PyPI].
- **SIRI**:
  - XSD v2.3 (repo `SIRI-CEN/SIRI`, branch v2.3, last commit 2026-11-10).
  - README: v2.2 is "The latest version of the XML Schema that matches the CEN documentation"; v2.3 is "improvements on v2.2" [F].
  - Python: `siri` 0.1.0 (2022) only [F PyPI].
- **NeTEx**: `NeTEx-CEN/NeTEx` master XSDs [F].
- **DATEX II**: only the copy embedded in the SIRI repo was read, and it is **DATEX II 2.0RC1** (old) [F]. DATEX II v3 was not read [gap].

### Cited Findings
- GTFS `feed_info.txt` [F]. — [gtfs.org reference #feed_infotxt](https://gtfs.org/documentation/schedule/reference/#feed_infotxt); read from [raw reference.md](https://raw.githubusercontent.com/google/transit/master/gtfs/spec/en/reference.md)
  - `feed_start_date`/`feed_end_date`: "The dataset provides complete and reliable schedule information for service in the period from the beginning of the `feed_start_date` day to the end of the `feed_end_date` day … consumers should treat [data outside it] mindful of its non-authoritative status".
  - `feed_version`: "String that indicates the current version of their GTFS dataset".
- GTFS "Dataset Publishing & General Practices" [F]. — [#dataset-publishing-general-practices](https://gtfs.org/documentation/schedule/reference/#dataset-publishing-general-practices)
  - "published at a public, permanent URL"; "a single file at a stable location always contains the latest official description of service";
  - "valid for at least the next 7 days … If possible … at least the next 30 days";
  - "The web-server hosting GTFS data should be configured to correctly report the file modification date".
- GTFS "File Requirements" [F]: comma-delimited; first line field names; UTF-8 with BOM "acceptable"; CRLF or LF; RFC 4180 quoting; files zipped at root level. — [#file-requirements](https://gtfs.org/documentation/schedule/reference/#file-requirements)
- SIRI XSD documentation strings [F]. — [siri_requests.xsd](https://raw.githubusercontent.com/SIRI-CEN/SIRI/v2.3/xsd/siri/siri_requests.xsd), [siri_request_errorConditions.xsd](https://raw.githubusercontent.com/SIRI-CEN/SIRI/v2.3/xsd/siri/siri_request_errorConditions.xsd)
  - `ResponseTimestamp` "Time individual response element was created";
  - `ProducerRef` "Unique identifier of Producer";
  - `RequestMessageRef` "Arbitrary unique reference to the request which gave rise to this message";
  - `Status` "Whether the request was processed successfully or not";
  - `MoreData` "Whether there is a further delivery message";
  - `DataReady` "Whether data delivery is ready to be fetched";
  - `ValidUntil` "End of data horizon of the data producer";
  - `ShortestPossibleCycle` "Minimum interval at which updates can be sent";
  - `HeartbeatInterval`.
- SIRI `IncrementalUpdates` [F]:
  - "Whether the producer will return the complete set of current data, or only provide updates to this data, i.e. additions, modifications and deletions".
  - The default is **false** in Vehicle/Stop Monitoring and Situation Exchange, **true** in Estimated Timetable.
  - `ChangeBeforeUpdates` is a change threshold before an update is sent.
  — [siri_vehicleMonitoring_service.xsd](https://raw.githubusercontent.com/SIRI-CEN/SIRI/v2.3/xsd/siri_vehicleMonitoring_service.xsd)
- SIRI-SX `RecordedAtTime`: "This must be the timestamp of the original data source and not that of an intermediate system, such as a data hub. This timestamp has to be changed by the source system with every update" [F]. — `siri_model/siri_situationActions.xsd`
- NeTEx `PublicationDelivery` [F]: `PublicationTimestamp` "Time of output of data"; `ParticipantRef`; `PublicationRequest` echo; `PublicationRefreshInterval` "How often data in publication is refreshed". — [NeTEx_publication.xsd](https://raw.githubusercontent.com/NeTEx-CEN/NeTEx/master/xsd/NeTEx_publication.xsd)
- NeTEx version support [F]: entity `version`, `created`, `changed`, `modification` "Nature of last modification: new, revise, delete, unchanged, delta. Default is 'new'", `status`; document-level `baseVersionRef` "Base version … on which document depends". — [netex_version_support.xsd](https://raw.githubusercontent.com/NeTEx-CEN/NeTEx/master/xsd/netex_framework/netex_responsibility/netex_version_support.xsd)
- DATEX II 2.0RC1 [F, old version]: `payloadPublication.publicationTime` (1..1); `feedType`; `updateMethod` ∈ {allElementUpdate, singleElementUpdate, snapshot}. — `xsd/datex2/DATEXIISchema.xsd` in the SIRI repo

### Per-concern table
| # | What it defines | Own payload | Generic contract | Spec URL | Label |
|---|---|---|---|---|---|
| 1 (data valid period) | GTFS `feed_start_date`/`feed_end_date` authoritative window | Native | Custom, with referenceable semantics (data coverage, not contract validity) | [#feed_infotxt](https://gtfs.org/documentation/schedule/reference/#feed_infotxt) | F |
| 3 / 4 | SIRI `ShortestPossibleCycle`, `HeartbeatInterval`; NeTEx `PublicationRefreshInterval`; GTFS "≥7 days valid" | Native | Custom, with referenceable semantics | SIRI / NeTEx XSDs; [#dataset-publishing-general-practices](https://gtfs.org/documentation/schedule/reference/#dataset-publishing-general-practices) | F |
| 6 | `feed_version`; NeTEx `version` + `modification` + `baseVersionRef` | Native | Custom, with referenceable semantics | [#feed_infotxt](https://gtfs.org/documentation/schedule/reference/#feed_infotxt), NeTEx XSD | F |
| 7 | GTFS: HTTP Last-Modified as publication time; SIRI `ResponseTimestamp`, `RecordedAtTime` = origin time; NeTEx `PublicationTimestamp`; DATEX `publicationTime` | Native | Custom, with referenceable semantics (role mapping) | as above | F |
| 9 (population) | SIRI `IncrementalUpdates`; DATEX `snapshot`; NeTEx `modification=delta` | Native | Custom, with referenceable semantics (adds to RFC 5005 / GTFS-RT) | as above | F |
| 9 (dialect) | GTFS file requirements | Native | Already covered by Table Dialect | [#file-requirements](https://gtfs.org/documentation/schedule/reference/#file-requirements) | F |
| 4 (deadline) | `ValidUntil` = end of data horizon, not delivery deadline | — | None | SIRI XSD | F / I |

### Inferences
- SIRI's `RecordedAtTime` rule (origin time, not hub time) is a citable definition for concern 7's "publication time" role. It separates source time from relay time [I].
- GTFS's "report the file modification date" is a mature standard telling providers that HTTP `Last-Modified` carries publication time. It supports using that header as a concern 7 source for file feeds over HTTP [I].

### Gaps
- DATEX II v3.x exchange specification (CEN/TS 16157-x) was not read; the 2.0RC1 copy is outdated.
- The CEN SIRI/NeTEx normative documents are paywalled (not attempted); only XSD documentation was read.

---

## Q8. EDIFACT UNB/UNZ and X12 ISA/IEA control segments

### Takeaway
Both define a sender-assigned interchange control reference, repeated in the trailer, and trailer counts of contained units. The normative texts are unreachable here: UNECE 403, GS1 EANCOM 403 (site, not network), X12 licensed. Only implementer guides and tool maps were read [S]. Nothing beyond ISO 20022 `BizMsgIdr` + `NbOfTxs` and the DFDL trailer finding.

### Cited Findings
- EDIFACT UNZ (SARS CUSCAR MIG) [S]: `0036 Interchange control count` M n..6 "Number of messages in interchange"; `0020 Interchange control reference` M an..14 "Must match Interchange control reference in UNB". — [SARS MIG UNZ](https://tools.sars.gov.za/EDI_Downloads/MIGS/CUSCAR_2_1_HTML/0369.htm); UNB header: [SARS UNB](https://tools.sars.gov.za/EDI_Downloads/MIGS/GENRAL_16A_1_HTML/031.htm)
- UNECE syntax pages (`service.unece.org/trade/untdid/…/trsdunb.htm`) returned 403 → **unreachable**. GS1 EANCOM pages returned 403 → **unreachable**. The Eurostat CIRCABC PDFs returned 401 → **unreachable**.
- X12 (pyx12 4.1.0 control map `x12.control.00501.xml`) [S]:
  - `ISA13 Interchange Control Number`, `ISA14 Acknowledgment Requested`, `ISA15 Usage Indicator` (P/T);
  - `IEA01 Number of Included Functional Groups`, `IEA02 Interchange Control Number`;
  - `GS06 Group Control Number`, `GE01 Number of Transaction Sets Included`.
  — [pyx12 on PyPI](https://pypi.org/project/pyx12/). X12 normative text: licensed, unreachable.
- Python: `pyx12` 4.1.0 (2026-11-06, "HIPAA X12 validator"), `pydifact` 0.2.3 [F PyPI].

### Per-concern table
| # | What it defines | Own payload | Generic contract | Label |
|---|---|---|---|---|
| 6 | Sender-assigned interchange control reference / number, echoed in the trailer | Native | Custom (semantics same as BAH `BizMsgIdr`) | S |
| 9 | Trailer counts (messages, groups, transaction sets) | Native | Standardised extension only via DFDL (verified B9) | S |
| 6 (duplicate rule) | Duplicate-detection rules not found in open text | Unreachable | — | — |

### Gaps
- ISO 9735 and X12 duplicate-interchange handling (e.g. TA1 acknowledgements) is not openly readable.

---

## Q9. Candidates worth adding / rejected and why

### Takeaway
No domain standard here should join the set as a document type. Every delivery layer is bound to its own payload, and most validate through XSD, FHIR logical models or UML/RDF, not JSON Schema. Four of them supply **citable definitions** that turn current custom overlay keys into "custom, with standardised values or referenceable semantics":
- FHIR Bulk Data 4.0 (ballot) for concerns 2, 3, 6, 7, 9;
- ISO 20022 BAH for concern 6;
- xBRL-CSV special values for concern 9 tokens;
- SDMX REST for concerns 1, 3, 4, 7.

### Worth adding (as referenced semantics in the org overlay; no new document type)
1. **FHIR Bulk Data manifest semantics, 4.0 Bulk Publish** [F text, ballot status]:
   - Gives a published rule that file contents at a URL are immutable and changed content needs a new URL. This is the first citable basis for concern 6 "different bytes under same identity = refuse/flag".
   - Also `transactionTime` (7), `updateCadence` (3/4), `count`/`fileSize` (2), and `output`/`deleted` + `#pending`/`#closed` (9).
   - Watch item until 4.0.0 is final. Adopt the manifest natively only when a provider is a FHIR Bulk server [I].
2. **ISO 20022 `CopyDuplicate1Code` + `PossibleDuplicate` + `Rltd`** as standardised values for an overlay sighting-class enum (concern 6) [F structure / S definitions].
3. **xBRL-CSV §3.2.4 special values** (`#empty`/`#nil`/`#none`, `##` escape) as the definitions behind Table Schema `missingValues` token labels (concern 9) [F].
4. **SDMX-REST `updatedAfter` / `includeHistory` / `asOf` (transactional time) and SDMX-ML `EmbargoDate`** as definitions for request semantics (3), bitemporal vocabulary (1, data level) and earliest-availability (4) [F].
5. Optional citations:
   - SIRI `RecordedAtTime` origin-time rule and GTFS "report the file modification date" for concern 7 role mapping;
   - GTFS `feed_start_date`/`feed_end_date` for data coverage windows;
   - DDI-CDI `SentinelValueDomain` for typed missing codes [F].

### Rejected as set members, and why [I unless marked]
- **FHIR Bulk manifest as generic catalogue/evidence format**: `type`/`count` are FHIR-specific; no digest; no JSON Schema (logical model only); STU3 has no versioned model. Data Package v2 manifest stays.
- **SDMX structures (DSD, DataConstraint, ProvisionAgreement, registry)**: bound to the SDMX information model. ProvisionAgreement has no timing fields [F]. No release calendar in 3.1 [F].
- **DDI-CDI 1.0**: dialect duplicates CSVW/Table Dialect [F]; no trailer property [F]; no JSON Schema (XMI/XSD/JSON-LD/OWL) [F]; no Python package found.
- **DDI-L 3.3 `DataFingerprint`/`OverallRecordCount`**: XML-only; duplicates BagIt / Data Package fixity.
- **FINOS CDM**: adds nothing beyond FpML coding schemes for concern 4.
- **xBRL-CSV as a CSV contract format**: requires XBRL concept mapping for every non-empty cell [F]; no JSON Schema; fixed comma dialect.
- **SIRI / NeTEx / DATEX II documents**: XSD-bound to transport payloads. CEN normative texts are paywalled.
- **EDIFACT / X12 envelopes**: normative text unreachable or licensed; semantics already covered by ISO 20022 + DFDL.

### Effect on concerns still custom after the verified run [I]
- **Concern 6, revision vs refusal**: was "none, confirmed". It is now **custom, with referenceable semantics**, via the FHIR Bulk Publish URL-immutability rule (ballot). The verified run's examination of OCFL/BagIt stands. The new citation is a provider obligation, not a consumer decision rule.
- **Concern 6, sighting**: custom → **custom, with standardised values** (ISO 20022 CopyDuplicate1Code / PossibleDuplicate).
- **Concern 9, absent vs explicitly empty**: Table Schema `missingValues` stays the carrier. Token *meanings* gain a citable source (xBRL-CSV §3.2.4; DDI-CDI sentinel split).
- **Concern 7, role mapping**: more referenceable definitions (FHIR `transactionTime`, SDMX `Prepared`/`Extracted`, SIRI `RecordedAtTime`, NeTEx `PublicationTimestamp`, GTFS Last-Modified practice). Still custom.
- **Concerns 3/4**: cadence-as-ISO-8601-duration has precedent (FHIR `updateCadence`, NeTEx `PublicationRefreshInterval`, SIRI `ShortestPossibleCycle`). There is still no deadline or calendar outside FpML.
- **Concerns 1, 5 (limit), 8, 10 (fault side), 11**: no change from this track.

### Gaps
- Adoption evidence (named adopters, deployment counts) was not gathered for any candidate this run.
- FHIR Bulk Data 4.0.0 final publication date and content are unknown as of 2026-12-03.
