# Consumer-side data interface contracts extended

Follow-up run with a wider search scope. It builds on `reports/Consumer-side data interface contracts.md` (first report) and `reports/Consumer-side data interface contracts verified.md` (verified report). Neither is edited here. Facts repeated from them keep their original labels.

- **Briefs:** `briefs/Consumer-side data interface contracts.md` (concerns, coverage classes, "smallest" ordering) and `briefs/Consumer-side data interface contracts extended.md` (this run's scope).
- **Notes:** `research_notes/Consumer-side data interface contracts extended/`, five tracks:
  - 01 data-space, usage-policy and EU standards;
  - 02 interface description and protocols;
  - 03 domain exchange standards (health, statistics, finance, reporting, transport, EDI);
  - 04 quality, evidence and provenance;
  - 05 data-contract, data-product and data-engineering ecosystem.
- **Cutoff and access date:** 2026-12-03.
- **Labels:** **[F]** first-hand (spec text, schema or code read, or a test run), **[S]** secondary (mirror, implementer guide, search extract), **[I]** inference. Every label is the track's label; none is upgraded. Inference added in this synthesis is marked [I].
- **Who did the work:** delegated research agents wrote all five tracks. This synthesis did not re-fetch sources or spot-check quotes.

Coverage classes are the brief's: **N** native · **SE** standardised extension · **C** custom extension · **—** none. Two sub-labels of C come from the verified report: **C-sv** "custom, with standardised values" (the key is ours, the values come from a published code list or vocabulary) and **C-rs** "custom, with referenceable semantics" (the key is ours, its meaning is defined by citable spec text). "(p)" means partial. **Δ** marks a change against the verified report.

---

## Summary

**The widened sweep leaves the core set unchanged and adds one validated sub-schema.** The Open Workflow DSL 1.1.0 `retryPolicy` moves non-HTTP retry limits (concern 5) from custom to standardised extension by `$ref` from the org overlay schema. A Python `jsonschema` test confirmed it [F + test]. That is the only move into a stronger class backed by a published schema. Concern 6 "revision vs refusal" moves out of "none": FHIR Bulk Data 4.0 Bulk Publish states that file contents at a URL are immutable. But that text is a ballot, and it is a provider obligation [F text / I fit]. Concern 8 gets standard *action* values from W3C ODRL 2.2 (`anonymize`, `delete`, `elapsedTime`). If the policy lives in its own file, the Eclipse Dataspace Protocol 2025-1 JSON Schema can validate it [F + test]. Six more concern parts move from bare custom to C-sv or C-rs: their keys stay ours, but their meanings now cite ISO 20022, Iceberg/Delta Sharing, xBRL-CSV, ISO 8000-8, OpenLineage, SDMX, schema.org and others. **No candidate removes overlap.** Most rejections were for *adding* a second product, catalogue or evidence model, or for lacking a JSON Schema. The EU Rolling Plan list that triggered this run yields ODRL (values) and OData (conditional, provider-side) only. Bitol released nothing between 2026-11-19 and 2026-12-03 [F].

### What changes against the verified report

| # | Concern (part) | Verified report | Now | Driver (standard, section) | Label |
|---|---|---|---|---|---|
| 1 | Valid period of a contract version | C (borrows `dct:valid` meaning) | **C-rs**, wider base Δ | schema.org [`validFrom`][sdo-vf]/[`validThrough`][sdo-vt]; SQL:2011 application time vs system time ([paper][sql2011]); SDMX [`validFrom`/`validTo`][sdmx-json], [`asOf`][sdmx-rest] (data level) | F / S (SQL:2011) / I |
| 3 | Request semantics (who initiates, delta request) | C | **C-sv / C-rs** Δ; timing tolerance still C | DSP 2025-1 [Data Transfer Types][dsp-transfer] push/pull; mobilityDCAT-AP [`communicationMethod`][mobility]; SDMX-REST [`updatedAfter`, `asOf`][sdmx-rest]; FHIR Bulk [`_since`/`_until`][fhir-query] | F / I |
| 5 | Retry limits, non-HTTP interfaces | C | **SE by reference** Δ | Open Workflow DSL 1.1.0 [§Retry][ow-retry], `$defs/retryPolicy` | F + test / I |
| 6 | Sighting class (new sighting, duplicate, possible resend) | C | **C-sv** Δ | ISO 20022 [head.001.001.04][bah] `CopyDuplicate1Code` (COPY, DUPL, CODU), `PssblDplct`, `Rltd` | F structure / S definitions |
| 6 | Delivery identity, table and sharing interfaces | C | **C-sv** for those interfaces only Δ | Delta Sharing [File `id`][ds-file]; Iceberg [`snapshot-id`, `_row_id`][iceberg-lineage] | F / I |
| 6 | Different bytes under the same identity: revision or refused | — (confirmed) | **C-rs**, ballot-dependent Δ | FHIR Bulk Data 4.0.0-ballot [Bulk Publish manifest][fhir-publish]: "if the content changes, the Data Provider SHALL publish it at a new URL"; Idempotency-Key [draft-09 §2][idem] (request side) | F / I |
| 7 | Which metadata gives publication time and revision order | C (role mapping) | **C-sv** on table interfaces; **C-rs** elsewhere Δ | Iceberg [`sequence-number`, `timestamp-ms`][iceberg-snap]; Delta Sharing [`_commit_version`, `_commit_timestamp`][ds-cdf]; FHIR [`transactionTime`][fhir-manifest]; SIRI `RecordedAtTime`; SDMX `Prepared`/`Extracted` | F / I |
| 8 | Redaction action | C | **C-sv** (overlay values); **SE (p)** if a separate ODRL policy file is validated by the DSP Offer schema Δ | ODRL 2.2 Vocabulary [§4.4.4 anonymize][odrl-anon], [§4.4.11 delete][odrl-del], [§4.5.9 elapsedTime][odrl-elapsed]; DSP 2025-1 `negotiation/contract-schema.json` ([repo][dsp-repo]) | F + test / I |
| 9 | Labels for "absent" vs "explicitly empty" | C (carrier: Table Schema `missingValues`, N) | **C-rs** Δ | [xBRL-CSV §3.2.4][xbrlcsv] `#empty`, `#nil`, `#none`, `##` escape; DDI-CDI [`SentinelValueDomain`][ddicdi] | F / I |
| 10 | Consequence of a rule failure | C (free-string `businessImpact`, `severity`) | **C-rs** Δ | [ISO 8000-8:2015 §5.1/§5.2][iso8000-8] "what it means not to comply"; OpenLineage [DataQualityAssertions 1-2-0][ol-dq] `severity` ("configured consequence") | F / I |

**Semantics added, class unchanged:**
- **2:** FHIR Bulk `count` and `fileSize` (ballot); IETF digest problem types; Iceberg, Delta Sharing and Parquet size and count fields as evidence sources. Deviation policy is still **none**. Croissant's "do not checksum live files" is prose guidance only [F/I].
- **4:** EU Frequency NAL as a cadence label; FHIR `updateCadence` (ISO 8601 duration, ballot); SDMX `EmbargoDate` ("not available before"). Still no deadline or calendar outside FpML [F/I].
- **9, population:** FHIR Bulk Publish `#closed` snapshot reset (ballot), SIRI `IncrementalUpdates`, DATEX II `snapshot`, NeTEx `modification=delta` [F].
- **9, trailer:** Parquet footer `num_rows` for Parquet drops. ISO 20022 `NbOfTxs`/`CtrlSum` structure is now [F] (was [S]).
- **10, failure class:** GraphQL September 2026 §7.1.6, OTel `cicd.pipeline.result`, RFC 9457 problem-type URIs and Open Workflow Standard Error Types widen the citable base. There is still no three-way standard [F/I].
- **11:** ISO 8000-8 §5.1 names the counts an evidence record should hold. OpenLineage can act as a parallel emitter [F/I].

### Revised recommended set

**Core: unchanged** [I].
- ODCS v3.2.0 (+ ODPS v1.1.0) as the contract hub.
- Frictionless Table Dialect + Table Schema v2 for file interfaces.
- OpenAPI 3.2 + Arazzo 1.1 for HTTP interfaces.
- OORS v0.8 + Data Package v2 manifest for evidence.
- The org overlay JSON Schema for `customProperties`.

**Optional, scoped additions** (earlier ones kept, new ones marked Δ) [I]:

| Addition | Scope | Concern | Cost |
|---|---|---|---|
| FpML coding schemes as values | Calendar-based offers | 4 | None beyond URIs |
| DFDL 1.0 | Fixed-width or trailer-bearing feeds | 9 | JVM (Daffodil) |
| BagIt Profile | Providers that deliver bags | 2, 6 | `bagit` / `bagit-profile` |
| **Δ Open Workflow DSL 1.1.0 `$defs/retryPolicy`**, `$ref`'d from the overlay schema | SFTP, object store, SQL, change log. Arazzo stays for HTTP and AsyncAPI steps | 5 | Pinned schema URL; YAML-format `$id`; renamed project |
| **Δ ODRL 2.2 action IRIs as overlay values** (Option A) | Every interface with received metadata to redact | 8 | None beyond IRIs |
| **Δ ODRL policy file validated by the DSP 2025-1 Offer schema** (Option B) | Only where usage restrictions or provider-published ODRL offers must be carried | 8 | One more document; org enum for actions; DSP quirks |
| **Δ Provider documents, referenced not authored:** AsyncAPI 3.1.0, OData CSDL JSON `$metadata`, GraphQL SDL | Only where the provider exposes that interface | 3, 6, 7, 9 | One more validator per type |
| **Δ OpenLineage** as a parallel evidence emitter | Only where pipelines already emit OpenLineage. OORS stays the contract-linked record | 11 | Custom `contractRef` facet |
| **Δ Citations in the overlay schema** (`description` per key) | All | 1, 3, 4, 6, 7, 9, 10, 11 | None: documentation, not validation |

**Still custom** after this run [I]:
- the valid-period structure and knowledge time (1): meanings now citable;
- request timing tolerance (3): no standard found;
- deadline computation and holiday dates (4);
- backoff parameters inside `retryPolicy` (5);
- identity key choice and the conflict decision (6): meanings now citable;
- which field plays the publication-time role (7);
- which received fields are redacted, and how (drop, hash, mask) (8);
- the population flag (9);
- the fault-side failure class (10);
- the provider deviation policy (2), which remains **none**.

---

## What the wider scope tested and what it yielded

The brief's test: a candidate qualifies if it (a) moves a concern from custom or none to native or standardised extension, (b) replaces something in `customProperties`, or (c) removes overlap in the current set. "Proven" means a published, versioned spec, open governance and evidence of use.

**Only (a) was met by a document-level addition, and only once.** That was Open Workflow `retryPolicy`, which is a sub-schema rather than a new document. Test (b) was met many times, but in a weaker form. Overlay *keys* stay, but their *values or meanings* now come from published text, as the FpML pattern did in the verified run. Test (c) was never met [I].

**The EU Rolling Plan list mostly describes the provider side** [I]. Track 01 read Rolling Plan 2026 §3.1.3 first-hand ([RP 2026][rp2026]) and the archived RP2021 page ([RP 2021][rp2021]) [F]. Its standards either describe datasets for publication (DCAT-AP family), govern organisations (ISO/IEC 38505, EN 18235), or are domain and IoT APIs (NGSI-LD, SAREF). None targets a consumer-side interface contract [I]. ODRL is the exception: it yields action values for concern 8. OData, also on the list, is useful only when a provider is an OData service.

**The EU Data Act moves nothing** [S-mirror / I]. Art. 33 obliges participants who *offer* data in data spaces to describe use restrictions, formats and APIs "in a machine-readable format". Art. 36 obliges smart-contract vendors. Neither defines a format. EUR-Lex was unreachable, so the text was read on a mirror. The harmonised standards under M/614 set requirements and evaluation criteria, not schemas. EN 18235-1 was published in March 2026 [S]. prEN 18235-3 was in public enquiry until 2026-07-31 [S catalogue]. The run treats the Data Act as a demand signal: data-space providers will publish DCAT-AP catalogues with ODRL policies, which a consumer contract could *reference* [I].

**The Bitol baseline did not move** between 2026-11-19 and 2026-12-03 [F]:
- the latest ODCS tag is still `v3.2.0`, and `dev` is still at 7c7597e;
- `main` gained one `vendors.md` line, for odcr, an ODCS v3 runtime claiming "freshness from slaProperties" and "source-to-target reconciliation" ([vendors.md][vendors]; tool claims [S]);
- the TSC repo gained RFC 0068 ODMS, a mesh inventory that "adds no schema, product or contract of its own" ([RFC 0068][rfc0068]);
- ODPS v1.1.0 and OORS v0.8.0 (v0.8.1 draft) are unchanged;
- no RFC is approved for an ODCS release after v3.2.0 ([RFC index][bitol-rfcs]).

**Published consumer-side examples: still none** [S]. The closest is Harrer and Wider's "Data Contracts" (2026-11-18). It says "we can use the exact same ODCS-defined structure to describe a consumer-driven contract", but all its worked examples are provider-side. They link ODCS to OpenAPI through `authoritativeDefinitions` ([martinfowler.com][fowler]; read via a fetch summary, [S]).

---

## Updated coverage matrix

### A. Set members and new candidates × concerns

Columns are the standards that hold structure in the set. "(new)" columns are this run's candidates. Cells repeat the first and verified reports' labels unless marked Δ.

| # | ODCS 3.2.0 | Frictionless v2 (Dialect, Schema, manifest) | OpenAPI 3.2 / Arazzo 1.1 | OORS 0.8 | Open Workflow 1.1 (new) | ODRL 2.2 / DSP 2025-1 (new) | Scoped options (FpML, DFDL, BagIt) |
|---|---|---|---|---|---|---|---|
| 1 | C ([customProperties][odcs-cp]); `version`, `contractCreatedTs` N(p) | C ([extensions][dp-ext]); `version`, `created` N(p) | C (`x-`) | | | — Δ: `dateTime` constrains a rule's exercise ([§4.5.6][odrl-dt]) | |
| 2 | Catalogue as dataset N(p) ([schema][odcs-schema-doc], [quality][odcs-dq]); digests C | `bytes`, `hash` N, evidence ([data-resource][dp-res]) | `Repr-Digest` header N(p) ([Header Object][oas-hdr]) | Deviation results N(p) ([results][oors-res]) | | — Δ | BagIt Profile SE, bags only ([spec][bagit-prof]) |
| 3 | `schedule` is for checks; C | | Request shape N ([OAS][oas]); Arazzo schedule — | | Δ `schedule` `every`/`cron`/`after` N(p), no tolerance; not adopted ([§Schedule][ow-sched]) | Δ DSP push/pull terms: C-sv ([transfer types][dsp-transfer]) | |
| 4 | SLA `frequency`, `timeOfAvailability` N(p) ([SLA][odcs-sla]) | | | | | — Δ: no cadence model | FpML `BusinessDayConventionEnum`, `businessCenterScheme` C-sv ([§5.19][fpml]) |
| 5 | C | | Arazzo `retryLimit`, `retryAfter` N, HTTP and AsyncAPI steps only ([Failure Action][arazzo-fa]) | | **Δ `retryPolicy` SE by `$ref`** ([§Retry][ow-retry]) | — Δ: `count` counts executions ([§4.5.5][odrl-count]) | |
| 6 | C | | ETag declarable as a header; meaning C | | | — Δ | BagIt `External-Identifier` SE, bags only |
| 7 | Metadata as dataset N(p); role C | | Header declared N, meaning C ([Header Object][oas-hdr]) | | | — Δ | |
| 8 | `classification` N(p), label only; action C | | C | | | **Δ action IRIs: C-sv as overlay values; SE (p) as a policy file validated by the DSP Offer schema** ([§4.4.4][odrl-anon], [§4.4.11][odrl-del], [§4.5.9][odrl-elapsed]) | |
| 9 | Several schema objects N; `encoding` N; trailer and population C | Dialect N ([table-dialect][dp-td]); `missingValues` objects N(p) ([table-schema][dp-ts]) | | | | — Δ: DSP `Distribution.format` is a free string that overlaps | DFDL `dfdl:assert` SE by reference, trailer ([GFD.240][dfdl]) |
| 10 | Indicator and objective N ([quality][odcs-dq]); `businessImpact`, `severity` free text; failure class C | | | `status` N(p) ([results][oors-res]) | Δ Standard Error Types: a value set, no fault side ([§Standard Error Types][ow-err]) | — Δ | |
| 11 | Out of the contract by design | Manifest N(p) ([data-resource][dp-res]) | | Results with `contract{contractId, version, server}` N ([fundamentals][oors-fund]) | | — Δ: DSP TransferProcess states describe a negotiated transfer | |

Basis per new column:
- **Open Workflow:** the DSL reference and schema were read, and `retryPolicy` was validated with `jsonschema` [F + test, track 02]. The schedule cell is the track's "N(p) if referenced" reading. It was not tested.
- **ODRL / DSP:** the W3C Recommendations and the DSP schemas were read, and the DSP Offer schema was run [F + test, track 01].

### B. Class now and referenced semantics per concern

Placement codes are the first report's: **K** static contract · **R** separate referenced specification · **E** execution-time evidence.

| # | Part | Verified | Now | Referenced sources (Δ = new this run) | Place |
|---|---|---|---|---|---|
| 1 | Valid period | C | **C-rs** Δ | [DCMI `dct:valid`][dct-valid] [F]. Δ schema.org [`validFrom`][sdo-vf] "when the item becomes valid" and [`validThrough`][sdo-vt] "after when the item is not valid" [F]. Δ SQL:2011 application-time vs system-time periods, closed-open ([paper][sql2011]) [S]. Δ SDMX `validFrom`/`validTo` and `asOf` on transactional time, data level only ([field guide][sdmx-json], [data.md][sdmx-rest]) [F]. JSON Schema 2020-12 has `date-time` and `duration` formats but no interval format ([§7.3.1][jsonschema]) [F] | K |
| 1 | Knowledge time | C (git merge time) | C, unchanged | No standard field for a document version's transaction time [I] | E / git |
| 2 | Sizes, digests, catalogue | C; SE with BagIt | Unchanged | [RFC 9530][rfc9530]. Δ FHIR Bulk `output[].count`; `fileSize` in the 4.0 ballot ([manifest][fhir-manifest], [logical model][fhir-lm]) [F]. Δ Iceberg `file_size_in_bytes`, `record_count` ([manifests][iceberg-man]); Delta Sharing `size`, `stats` ([File][ds-file]); Parquet `num_rows` ([thrift][parquet]): evidence sources for those interfaces [F] | K / E |
| 2 | Provider deviation policy | — | **—**, unchanged | Δ Croissant 1.1 "recommends not to specify checksum on files which are expected to be updated" ([spec][croissant]): prose only [F/I]. Δ digest problem types `#digest-mismatched-values` etc., as outcome labels, server-side ([draft-06][digest-pt]) [F/I] | K |
| 3 | Request shape | N (OpenAPI, Arazzo) | Unchanged | Δ OData request conventions, for OData providers only ([4.01 §8.2.8][odata-401]) [F] | R |
| 3 | Who initiates, delta requests | C | **C-sv / C-rs** Δ | [RFC 5545][rfc5545] RRULE. Δ DSP push/pull and finite/non-finite ([transfer types][dsp-transfer]) [F]. Δ mobilityDCAT-AP `communicationMethod` ([1.1.0][mobility]) [F]. Δ SDMX-REST `updatedAfter`, `includeHistory`, `asOf` ([data.md][sdmx-rest]) [F]. Δ FHIR `_since`/`_until` ([query parameters][fhir-query]) [F]. Δ RateLimit `q`/`w`, still a draft ([draft-12][ratelimit]) [F] | K |
| 3 | Timing tolerance | C | C, unchanged | None found. Open Workflow `schedule` and ODRL `timeInterval`/`delayPeriod` have no tolerance window [F] | K |
| 4 | Cadence, deadline, calendar | C-sv (FpML) | Unchanged | [FpML §5.19][fpml]. Δ EU Frequency NAL, which DCAT-AP says "MUST be used" for `dct:accrualPeriodicity` ([controlled vocabularies][dcatap-cv]) [F]; its terms were not read. Δ FHIR `updateCadence` (ISO 8601 duration; ballot) ([publish][fhir-publish]) [F]. Δ SDMX `EmbargoDate` "before which the data … is not available" ([SDMXMessage.xsd][sdmx-msg]) [F]. Δ NeTEx `PublicationRefreshInterval` ([xsd][netex-pub]) [F] | K, calendar R |
| 5 | Retries, HTTP | N (Arazzo) | Unchanged | [RFC 9110 Retry-After][rfc9110-ra]. Δ FHIR Bulk "exponential backoff", 429 and no retry maximum ([status request][fhir-status]) [F] | R |
| 5 | Retries, non-HTTP | C | **SE by reference** Δ | Open Workflow DSL 1.1.0 `$defs/retryPolicy` ([§Retry][ow-retry]) [F + test] | K |
| 6 | Identity | C; SE with BagIt | C; **C-sv** on table interfaces Δ | [CloudEvents `source`+`id`][ce-id]. Δ Delta Sharing File `id` "guaranteed to have the same id across multiple requests" ([File][ds-file]) [F]. Δ Iceberg `snapshot-id`, `_row_id` ([row lineage][iceberg-lineage]) [F]. Δ ISO 20022 `BizMsgIdr` ([head.001][bah]) [F structure / S definition] | K |
| 6 | Sighting | C | **C-sv** Δ | Δ ISO 20022 `CopyDuplicate1Code` {CODU, COPY, DUPL}, `PssblDplct`, and rule R1 "If CopyDuplicate is present, then Related MUST be present" ([XSD][bah] [F]; definitions from the [Lynx guide][bah-lynx] [S]) | K; sightings E |
| 6 | Revision vs refusal | — | **C-rs**, ballot-dependent Δ | Δ FHIR Bulk Publish: "For a given file URL, file contents are immutable" ([4.0 ballot][fhir-publish]) [F]. Δ Idempotency-Key: same key, different payload ⇒ "SHOULD reply with an HTTP 422" ([draft-09][idem]) [F; draft, request side] | K |
| 7 | Publication time, revision order | C | **C-sv** on table interfaces; **C-rs** elsewhere Δ | CloudEvents [`sequence`][ce-seq], [`recordedtime`][ce-rt]; [RFC 9110 Last-Modified][rfc9110-lm]. Δ Iceberg `sequence-number` "monotonically increasing", `timestamp-ms` ([snapshots][iceberg-snap]) [F]. Δ Delta Sharing `_commit_version`, `_commit_timestamp` ([CDF][ds-cdf]) [F]. Δ FHIR `transactionTime` ([manifest][fhir-manifest]) [F]. Δ SIRI `RecordedAtTime` "must be the timestamp of the original data source" ([SIRI repo][siri]) [F]. Δ SDMX `Prepared`, `Extracted` ([xsd][sdmx-msg]) [F]. Δ GTFS "correctly report the file modification date" ([practices][gtfs-practices]) [F]. Δ SQL:2011 system time [S] | K; values E |
| 8 | Classification of received metadata | N(p) (ODCS label) | Unchanged | [CloudEvents `data-classification`][ce-dc]. Δ TLP values `red`, `amber`, `green`, `clear` via SPDX `ConfidentialityLevelType` ([model][spdx-tlp]) [F] | K |
| 8 | Redaction action | C | **C-sv**; **SE (p)** with a policy file Δ | Δ ODRL `anonymize`, `delete`, `elapsedTime`; AssetCollection `refinement` for field selection ([model §2.5.5][odrl-refine]) [F]. The field list and method stay ours [I] | K, or R for Option B |
| 9 | Dialect | N (Table Dialect) | Unchanged | Δ DDI-CDI `PhysicalSegmentLayout` duplicates it; no trailer property ([field docs][ddicdi]) [F] | R |
| 9 | Absent vs explicitly empty | C labels; N(p) carrier | **C-rs** labels Δ | Δ xBRL-CSV: empty cell = no value; "#empty represents an empty string value. #nil represents the nil value" ([§3.2.4][xbrlcsv]) [F]. Δ DDI-CDI substantive vs sentinel value domains ([field docs][ddicdi]) [F] | R |
| 9 | Trailer, record count | SE by reference (DFDL) | Unchanged | Δ Parquet `required i64 num_rows` ([thrift][parquet]) [F]. Δ ISO 20022 `NbOfTxs` required, `CtrlSum` optional ([pain.001.001.12][pain001]) [F structure] | R / E |
| 9 | Population stated whole | C-rs | Unchanged, wider base | [RFC 5005 §2][rfc5005], [GTFS-RT][gtfsrt]. Δ FHIR Bulk Publish `#closed` "reset their dataset to a new snapshot" (ballot) ([publish][fhir-publish]) [F]. Δ SIRI `IncrementalUpdates` ([xsd][siri-vm]) [F]. Δ NeTEx `modification` new/revise/delete/unchanged/delta ([xsd][netex-ver]) [F]. DATEX II `updateMethod=snapshot` (2.0RC1 only) [F] | K |
| 10 | Indicator | N (ODCS) | Unchanged; optional ISO link | Δ ISO/IEC 25024 §8.2–8.16 ([preview][iso25024]) and 5259-2 §6 ([preview][iso5259-2]) characteristic names. Linked via quality `authoritativeDefinitions`, because the ODCS `dimension` enum is closed ([schema][odcs-json]) [F/I] | K |
| 10 | Objective, consequence | N objective; consequence C | **C-rs** consequence Δ | Δ ISO 8000-8 §5.1/§5.2: per rule "the definition of how compliance is to be measured" and "a description of what it means not to comply" ([sample][iso8000-8]) [F]. Δ OpenLineage `severity` "error (blocks pipeline execution) or warn" ([1-2-0][ol-dq]) [F] | K |
| 10 | Failure class | C, partial rs | Unchanged, wider base | [RFC 9110 §15.5][rfc9110-155]/[§15.6][rfc9110-156]; OTel span rules ([recording errors][otel-rec]). Δ GraphQL: "A request error is typically the fault of the requesting client"; "An execution error is typically the fault of a GraphQL service" ([§7.1.6][graphql-err]) [F]. Δ OTel `cicd.pipeline.result` `failure` vs `error`, release candidate ([registry][otel-cicd]) [F]. Δ RFC 9457 `type` URIs and the IANA registry ([§4.2][rfc9457], [registry][iana-pt]) [F]. Δ Open Workflow Standard Error Types ([§][ow-err]) [F] | K |
| 11 | Execution evidence | N (OORS + manifest) | Unchanged | Δ ISO 8000-8 §5.1: "the number of checks performed for each rule", "the number of occurrences that comply with each rule", and the list of rules not checked ([sample][iso8000-8]) [F]. Δ OpenLineage TestRunFacet, InputStatistics `rowCount`/`size`/`fileCount` ([TestRunFacet][ol-test], [InputStatistics][ol-in]) [F] | E |
| — | Contract schema evolution (outside the 11) | Not assessed | C-sv option | Δ xRegistry `compatibility` enum backward…full_transitive, rc4 ([core][xreg]) [F]. Δ OData §5.2 safe vs breaking changes ([4.02][odata-402-ver]) [F]. Both are values or rules for the overlay, not documents [I] | K |

---

## Decisions behind the moved cells

**Concern 5 splits by interface, not by standard** [I, on F]. Arazzo 1.1 keeps HTTP and AsyncAPI steps. The Open Workflow `retryPolicy` covers SFTP, object storage, SQL and the change log. Each interface then has one retry owner. Open Workflow adds a total-duration limit, backoff kind and jitter, which Arazzo lacks [F]. Track 02 validated a sample against `$defs/retryPolicy` with `Draft202012Validator`:
- `{delay:{seconds:30}, backoff:{exponential:{}}, limit:{attempt:{count:5}, duration:{minutes:30}}, jitter:{from:{seconds:1}, to:{seconds:5}}}` was valid;
- `{limit:{attempt:{count:"five"}}, maxRetries:3}` failed with two errors (type, and an unevaluated property) [F + test].

The limits are real:
- backoff kinds are typed only as `object`, so factor and maximum stay ours;
- `when`/`exceptWhen` are jq runtime expressions, which the overlay should exclude;
- the only Python SDK, `serverlessworkflow-sdk` 1.0.0 (2022), "conforms to … v0.8" [F];
- the project was renamed from Serverless Workflow to Open Workflow in 2026 [F].

**Concern 6 "revision vs refusal": the tracks disagree, and the notes resolve it toward C-rs** [I]. Track 05 concluded it "remains none". That conclusion rested on table formats and schema registries, which version everything and so never face the question. Track 03 found the first published text that *forbids* different bytes under one delivery identity: FHIR Bulk Publish requires a new URL for changed content ([4.0 ballot][fhir-publish]) [F]. A consumer rule "same identity, different bytes ⇒ provider violation ⇒ refuse" can cite it. Three caveats apply:
- it is a **provider obligation**, not a consumer decision rule;
- it exists **only in a ballot** (2026-08-07);
- the IETF Idempotency-Key fingerprint rule is the same idea, but request-side and still a draft ([draft-09][idem]) [F].

If the ballot text changes, this cell falls back to "none".

**Concern 8: prefer values over a second document** [I, track 01]. ODRL is the only published vocabulary found that names the *action* rather than a label [I]. Option A puts ODRL action IRIs and an `xsd:duration` retention in the overlay. It adds no document and no validator. Option B writes a separate ODRL policy validated against DSP `contract-schema.json#/definitions/Offer`. ODRL itself publishes **no JSON Schema** ([§5.2][odrl-json]) [F]. Track 01's run with `jsonschema` 4.26.0 found these behaviours [F + test]:
- an Offer with `permission use` and `obligation delete` with `elapsedTime eq P90D` is valid;
- operator `within` is rejected;
- an obligation-only Offer is rejected, and `@type` must be `Offer` or `Agreement`, so ODRL `Set` is refused;
- extra keys inside a duty are accepted unvalidated;
- against the root schema, a target-less Offer fails a `oneOf`, so validate against the definition;
- actions and left operands are free strings, so an org enum is still needed.

Option B pays off only if the contract must also carry usage restrictions, or must reuse offers that data-space providers publish under Art. 33 [I].

**Concern 7 gains named values only where the interface defines them** [I, track 05]. Iceberg and Delta Sharing carry revision order and commit time natively. The contract still has to say which field it relies on. Iceberg documents `timestamp-ms` as "used for garbage collection and table inspection", which makes it a commit time, not a business publication time [F]. Treating it as one is an org decision.

**Concerns 1, 9 and 10 gain definitions, not structure** [I]. SQL:2011 rests on a secondary paper, because ISO 9075-2 is paywalled [S]. schema.org `validThrough` is ambiguous between an inclusive and an exclusive end, so the overlay must state half-open intervals itself [I, track 04]. xBRL-CSV is the only spec read that gives *distinct* tokens for empty string, nil and no value, with an escape rule [I, track 03]. ISO 8000-8 is the strongest normative text for the per-rule triple: measurement, meaning of non-compliance, deviation registration. But it has no schema and no URIs [F/I].

**Coherence (original Q4) holds with two new references** [I]:
- overlay schema → Open Workflow schema, by `$ref`; validated;
- ODCS → ODRL policy file, by root `authoritativeDefinitions` (Option B only); link shape only.

The new glue:
- a YAML-aware schema retriever, or a vendored JSON copy, because the Open Workflow `$id` ends in `.yaml` [I];
- an org enum of ODRL actions and left operands (Option B);
- citations kept in the overlay schema's `description` per key. `customProperties` items cannot carry `authoritativeDefinitions` (verified A1/A2) [F].

---

## Profiles of new standards that contribute

Standards that join the set, become conditional, or supply values. Rejected candidates are in the next section. All accessed 2026-12-03. "Not collected" means the track gathered no adoption evidence.

| Standard | Version (date) | Governance | Cadence | Validator, Python preferred | Adoption evidence | Role |
|---|---|---|---|---|---|---|
| Open Workflow DSL (formerly Serverless Workflow) | 1.1.0 tag; main 2026-11-24; release date not read [F] | CNCF Sandbox since 2020-07-14 [F] | 1.0.1–1.0.3, then 1.1.0 [F tags] | JSON Schema 2020-12 at `open-workflow-specification.org/schemas/1.1.0/workflow.yaml`; `jsonschema` tested; SDK v0.8 only [F] | Not collected | SE for 5 |
| W3C ODRL 2.2 | REC 2018-02-15 ([model][odrl-model], [vocab][odrl-vocab]) [F] | W3C; ODRL CG; Digital Policy WG charter in draft [F] | None since 2018; 3.0 targeted Q4 2027–2028 [F charter] | No JSON Schema; no ODRL package on PyPI; generic rdflib 7.6.0, pySHACL 0.40.2, PyLD 3.3.0 [F] | DSP uses it for all policies [F]; Rolling Plan 2026 [F]; JPEG Trust claim [S] | Values for 8 |
| Eclipse Dataspace Protocol | 2025-1-err2; HEAD 2026-09-11; Apache 2.0 ([spec][dsp-spec]) [F] | Eclipse Dataspace WG (IDSA before) [F]; submitted as ISO/IEC 26450, FDIS [S] | 2024-1 → 2025-1 + 2 errata in about 18 months [F] | 25 JSON Schemas, draft 2019-09; `jsonschema` tested on Offer; no DSP Python package [F] | Eclipse press text [S]; prEN 18235-3 Annex A [S] | Offer schema for Option B; push/pull values |
| AsyncAPI | 3.1.0; tag commit 2026-01-31 [F] | AsyncAPI Initiative, Linux Foundation [S] | 3.0.0 → 3.1.0 [F] | Official JSON Schema, draft-07 ([repo][asyncapi-schemas]); generic `jsonschema` only [F/I] | Not collected | Conditional: event and change-log channels |
| OData | 4.01 OASIS Standard 2020-04-23; 4.02 CS01 2026-10-20; ISO/IEC 20802-1/-2:2016 = v4.0, confirmed 2025 [F] | OASIS OData TC [F] | About 6 years [F/I] | `csdl.schema.json`, draft-04; Core vocabulary validated with 0 errors; `pyodata` is V2 only [F] | Not collected | Conditional: OData providers |
| GraphQL | September 2026 edition (2026-11-12) [F] | GraphQL Specification Project, JDF; OWFa 1.0 [F] | 2021 → 2025 → 2026 [F] | `graphql-core` 3.3.2 [F] | Not collected | Semantics for 10; SDL conditional |
| RFC 9457 + IANA HTTP Problem Types | RFC July 2023; registry updated 2026-06-26 [F] | IETF; "Specification Required" [F] | — | — | — | Values for 10 |
| HL7 FHIR Bulk Data Access | 3.0.0 STU3 2025-12-11; 4.0.0-ballot 2026-08-07 [F] | HL7 FHIR Infrastructure; balloted [F] | New STU every 2–4 years [F] | FHIR logical model (4.0 ballot); no JSON Schema found; `fhir.resources` 8.4.0 and `fhirpy` 2.3.3 not checked against it [F/I] | Not verified | Semantics 2, 3, 4, 6, 7, 9 |
| ISO 20022 Business Application Header | `head.001.001.04` XSD, generated 2024-03-18 [F] | ISO 20022 RA (pages 403) | — | XSD; `pyiso20022` 1.6.2 [F] | Not collected | Values for 6 |
| xBRL-CSV | REC 2021-10-13, errata 2023-04-19 [F] | XBRL International [F] | — | Conformant processors; no JSON Schema; Arelle 2.47.6, xBRL-CSV support unverified [F] | Not collected | Semantics for 9 tokens |
| SDMX | SDMX-ML 3.1; SDMX-JSON 2.1.0; SDMX-REST 2.2.2 [F] | SDMX TWG repos [F] | — | JSON Schemas (draft 2019-09) and XSDs; `sdmx1` 2.28.0, `pysdmx` 1.23.0 [F] | Not collected | Semantics 1, 3, 4, 7 |
| GTFS Schedule, SIRI, NeTEx | GTFS reference (google/transit, 2026-11-24); SIRI XSD 2.3 (2.2 matches CEN); NeTEx master [F] | google/transit; CEN [F] | — | `gtfs-kit` 14.3.0; `siri` 0.1.0 (2022) [F] | Not collected | Semantics 1, 3, 4, 6, 7, 9 |
| ISO 8000-8:2015; ISO/IEC 25012:2008, 25024:2015, 5259-2:2024 | First editions; 8000-8 confirmed 2022 [S] | ISO, ISO/IEC JTC 1 SC 7 / SC 42 [F] | 5-year review [I] | None: no schema, code list or URIs [I] | — | Semantics 10, 11 |
| SQL:2011 (ISO/IEC 9075) | 9075-11:2023, 5th edition [F preview]; 9075-2 not read | ISO/IEC JTC 1 | — | — | — | Semantics 1, 7 [S] |
| schema.org `validFrom`/`validThrough` | Current pages [F] | schema.org | — | — | Used on Offer, Permit etc., not Dataset [F] | Naming for 1 |
| OpenLineage facets | Core 2-0-2; DataQualityAssertions 1-2-0 (`status` unreleased after 1.55.0); TestRunFacet 1-0-2 [F] | LF AI & Data [S] | Frequent [S] | Per-facet JSON Schemas; `openlineage-python` 1.55.0 (2026-10-29) [F] | dbt emits TestRunFacet [F, CHANGELOG] | Optional emitter; semantics 10 |
| OpenTelemetry semantic conventions | v1.45.0; `cicd` release candidate [F] | CNCF OpenTelemetry | Frequent | — | — | Semantics for 10 |
| Iceberg table spec; Delta Sharing; Parquet | Iceberg v1–3 adopted, v4 not adopted; Delta Sharing PROTOCOL.md 2026-11-23; parquet.thrift master 2026-11-30 [F] | ASF; Linux Foundation (Delta Lake); ASF [F] | — | `pyiceberg` 0.12.0; `delta-sharing` 1.5.0; `pyarrow` 26.0.1 [F] | Not collected | Values 6, 7; evidence 2, 9 |
| DCAT-AP 3.0.1 / mobilityDCAT-AP 1.1.0 | DCAT-AP 3.0.1 (© 2024; 3.0.2 draft); mobilityDCAT-AP Recommendation 2025-01-17 [F] | SEMIC / Interoperable Europe; NAPCORE [F] | — | SHACL only, no JSON Schema; pySHACL 0.40.2 [F] | — | Values 3, 4 only |
| SPDX 3.0.1 (TLP vocabulary only) | 3.0.1 (2024-12-12); 3.1-rc1 (2026-01-24) [F] | SPDX, Linux Foundation [F] | — | JSON Schema 2020-12; `spdx-tools` 0.8.5 writes v3 but cannot read it [F] | — | Values for 8 |
| xRegistry | 1.0-rc4; last commit 2026-12-02 [F] | CNCF; split from CloudEvents in April 2023 [F] | rc1 → rc4 | No Python package [F] | Not collected | Values for schema evolution; watch |

---

## Rejected candidates

One line each. The reasons are the tracks'; labels are carried over.

**Track 01: data-space, usage-policy, EU**
- **DSP protocol, catalogue, negotiation, `DataAddress`:** need a provider connector; `DataAddress` overlaps ODCS `servers`; no timing, integrity or SLA fields [F/I].
- **ODRL temporal constraints for 1, 3 and 4:** they constrain when a rule is exercised; no cadence, calendar or tolerance [F/I].
- **ODRL Data Spaces profile:** an immature CG draft that still contains "[cite: 1]" artefacts ([draft][ods]) [F].
- **EU Data Act Art. 33/36:** obligations on providers and smart-contract vendors; no format [S-mirror].
- **EN 18235 series, CWA 18125/18245:** requirements and evaluation criteria; paywalled; Part 3 is a draft [S / F draft excerpt].
- **DCAT-AP family as documents (incl. HVD, StatDCAT-AP, GeoDCAT-AP):** RDF + SHACL only; nothing beyond DCAT 3 for concerns 1–11 [F/I].
- **SEMIC Core Vocabularies, ADMS:** business-entity or asset-catalogue vocabularies; ADMS overlaps ODCS `id`/`version`/`status` [F RP / I].
- **W3C DUV:** a 2016 Working Group Note about usage feedback ([DUV][duv]); weak overlap with OORS [F/I].
- **ISO/IEC 38505-1/-2/-3:** governance guidance; paywalled; no machine format [I].
- **ETSI NGSI-LD:** a provider API; `ngsildclient` last released 2022 [F PyPI]. Its temporal properties were not read [S].
- **Gaia-X / IDSA information model, SIMPL, DSSC Blueprint:** subsumed by DSP + ODRL + DCAT, or middleware and architecture; not read first-hand [I].

**Track 02: interface description and protocols**
- **ISO/IEC 20802-1/-2:2016:** still OData v4.0, confirmed 2025; cite the OASIS 4.01 text instead [F].
- **xRegistry as a set member:** a registry service with a REST API, at release candidate; no concern moves [F/I].
- **Arrow Flight SQL, ADBC, Substrait:** protocols, APIs and query plans with runtime metadata only [F/I].
- **ISO 9075-11 INFORMATION_SCHEMA as a contract:** a runtime self-description; use it as a check source [F scope / I].
- **JSON:API 1.1:** a payload convention with no per-API description language; overlaps OpenAPI [F/I].
- **GraphQL SDL as a set member:** a provider document, referenced only where the provider is GraphQL [I].
- **RFC 9111, 9651, 9264, 9727:** cache age, typed header values and API discovery; no concern moves [F].
- **IETF idempotency-key and ratelimit drafts as members:** 9–12 revisions since 2021; unproven until published as RFCs [I].
- **A CDC envelope standard:** none exists; CloudEvents has no CDC extension [F].

**Track 03: domain exchange**
- **FHIR Bulk manifest as a generic catalogue or evidence format:** `type` and `count` are FHIR-specific; no digest; no JSON Schema [F/I].
- **SDMX structures (DSD, DataConstraint, ProvisionAgreement, registry):** bound to the SDMX model; ProvisionAgreement has no timing fields; no release calendar in 3.1 [F].
- **DDI-CDI 1.0:** the dialect duplicates CSVW and Table Dialect; no trailer; no JSON Schema; no Python package [F].
- **DDI Lifecycle 3.3 `DataFingerprint`, `OverallRecordCount`:** XML only; duplicates BagIt and Data Package fixity ([xsd][ddil]) [F/I].
- **FINOS CDM:** nothing beyond the FpML coding schemes; `finos-cdm` 7.12.0 exists [F].
- **xBRL-CSV as a CSV contract format:** every non-empty cell must map to an XBRL fact; fixed comma dialect [F].
- **SIRI, NeTEx, DATEX II documents:** XSD-bound to transport payloads; CEN texts paywalled; only DATEX II 2.0RC1 was read [F].
- **EDIFACT and X12 envelopes:** normative texts unreachable or licensed; semantics covered by ISO 20022 + DFDL [S].

**Track 04: quality, evidence, provenance**
- **SPDX 3.0.1 Dataset/Build:** overlaps OORS + manifest; Python cannot read v3; concern-8 fields are labels or free text ([DatasetPackage][spdx-301]) [F/I].
- **CycloneDX 1.7 (ECMA-424 2nd ed.):** same overlap; `classification` and `sensitiveData` are free strings; no per-check results ([1.7][cyclonedx]) [F/I].
- **Croissant 1.1 + RAI 1.0:** verdict unchanged; ML-oriented JSON-LD with no JSON Schema; overlaps the manifest [F/I].
- **PROV-JSONLD:** now JSON-Schema validated (draft-07), but a W3C Member Submission with "no endorsement"; overlaps OORS ([submission][prov-jsonld]) [F/I].
- **OWL-Time:** RDF only, Candidate Recommendation Draft [F].
- **OTel Logs data model as an evidence record:** stable, but has no data-read semantics [F/I].
- **ISO 8000 / 25012 / 25024 / 5259 as formats:** none exist; paywalled, no URIs [I].
- **DataHub open assertions, Open DataQoS, CloudDQ, DataWorks:** product-bound or proposal-stage [S].

**Track 05: data-contract and data-engineering ecosystem**
- **Open Data Mesh DPDS / DSAS 1.0.0:** an envelope with opaque `specification` + `definition` slots; overlaps Bitol ODPS; dormant since 2025-01; its "expectations" are producer-side ([DPDS][dpds]) [F/I].
- **LF Open Data Product Specification 4.2:** SLA and DQ enums add nothing beyond ODCS; a second product model; one `checksum` string with no algorithm ([v4.2][lfodps]) [F/I].
- **dbt contracts and sources:** no normative open spec; `dbt-jsonschema` is an editor aid; freshness warn/error duplicates ODCS thresholds [F/I].
- **Avro Schema Resolution:** normative, but Avro-only [F/I].
- **Iceberg, Delta Sharing, Parquet as set members:** interface and file facts, used as values and evidence sources only [F/I].

---

## Composition example: only the changed parts

Explanatory, not an implementation. It extends the first report's SFTP example (`acme-prices`); unchanged documents are omitted. Names, ids and versions are illustrative.

```text
contracts/acme-prices/
  acme-prices.odcs.yaml               # ODCS v3.2.0; overlay keys below are new or re-based
  org-consumer-ext-1.1.0.schema.json  # overlay schema; now $refs Open Workflow retryPolicy and cites definitions
  acme-prices.odrl.json               # OPTIONAL, Option B only: ODRL policy
                                      #   → DSP 2025-1 negotiation/contract-schema.json#/definitions/Offer
evidence/<runId>/
  results-acme-prices.oors.yaml       # OORS v0.8.0, same document type; counts follow ISO 8000-8 §5.1
```

Overlay schema fragment (JSON Schema, shown as YAML). Definitions live in `description` because `customProperties` items cannot carry `authoritativeDefinitions`:

```yaml
$defs:
  retry:                                  # concern 5, non-HTTP: SE by reference
    $ref: https://open-workflow-specification.org/schemas/1.1.0/workflow.yaml#/$defs/retryPolicy
  sightingClass:                          # concern 6: C-sv
    enum: [original, duplicate, possibleDuplicate, copy]
    description: "After ISO 20022 head.001 CopyDuplicate1Code and PossibleDuplicate"
  onDifferentBytes:                       # concern 6: C-rs
    enum: [refuse, newRevision]
    description: "refuse = FHIR Bulk Data 4.0 (ballot) Bulk Publish: file contents at a URL are immutable"
  redaction:                              # concern 8: C-sv (Option A)
    type: object
    required: [action]
    properties:
      action:
        enum: ["http://www.w3.org/ns/odrl/2/anonymize", "http://www.w3.org/ns/odrl/2/delete"]
      method: {enum: [drop, hash, mask]}  # ours: no standard found
      retention: {type: string, format: duration, description: "Meaning of odrl:elapsedTime"}
  ruleSemantics:                          # concern 10: C-rs
    type: object
    properties:
      nonCompliance: {type: string, description: "ISO 8000-8 §5.1: what it means not to comply"}
      consequence:   {enum: [block, warn], description: "As OpenLineage DQ assertion severity error/warn"}
      failureClass:
        enum: [consumerFault, providerFault, expectedAbsence]
        description: "Cites RFC 9110 §15.5/15.6, GraphQL Sept 2026 §7.1.6, OTel cicd.pipeline.result"
```

Contract fragments:

```yaml
# acme-prices.odcs.yaml (ODCS v3.2.0): changed parts only
servers:
  - id: sftp-prod
    type: sftp
    customProperties:
      - property: retry                   # validated by the Open Workflow $def via the overlay
        vendor: org
        value:
          delay: {seconds: 30}
          backoff: {exponential: {}}      # factor and maximum are ours; the $def types this as object
          limit: {attempt: {count: 5}, duration: {minutes: 30}}
          jitter: {from: {seconds: 1}, to: {seconds: 5}}
schema:
  - id: received_metadata                 # received file attributes as a dataset (first report's tip)
    properties:
      - name: download_url
        classification: restricted
        customProperties:
          - property: redaction
            vendor: org
            value: {action: "http://www.w3.org/ns/odrl/2/delete", method: drop, retention: P0D}
  - id: prices
    quality:
      - id: row_count
        metric: rowCount
        mustBeGreaterThan: 0
        authoritativeDefinitions:         # optional ISO characteristic link; dimension enum stays closed
          - type: isoQualityCharacteristic
            url: <ISO/IEC 25012 completeness clause>
        customProperties:
          - property: ruleSemantics
            vendor: org
            value: {nonCompliance: "file has no data rows", consequence: block, failureClass: providerFault}
customProperties:
  - property: deliveryIdentity
    vendor: org
    value:
      key: [fileName, businessDate]
      sightingClass: [original, duplicate]
      onDifferentBytes: refuse
  - property: validTime                   # names after schema.org validFrom/validThrough; half-open stated by us
    vendor: org
    value: {validFrom: 2026-12-01T00:00:00Z}
```

Token labels in Table Schema (concern 9). The carrier is unchanged; the meanings now cite xBRL-CSV §3.2.4:

```json
"missingValues": [
  {"value": "",     "label": "absent"},
  {"value": "#nil", "label": "explicitNull"}
]
```

Evidence fragment. The OORS document type is unchanged; these counts are the ones ISO 8000-8 §5.1 asks for:

```yaml
# results-acme-prices.oors.yaml (OORS v0.8.0), sketch
contract: {contractId: acme-prices, version: 2.2.0, server: sftp-prod}
results:
  - relatesTo: schema/prices/quality/row_count
    status: pass
    measure: {rowCount: 1204, failedRowCount: 0}   # checks performed / compliant occurrences
  - relatesTo: schema/prices/quality/trailer_count
    status: skip                                   # rules not checked are listed
```

New references and what validates them:

| Reference | Mechanism | Validated? |
|---|---|---|
| Overlay schema → Open Workflow `retryPolicy` | JSON Schema `$ref` | Yes; the sub-schema was tested with `jsonschema` [F]. The YAML `$id` needs a YAML-aware retriever or a vendored copy [I] |
| ODCS → ODRL policy file (Option B) | Root `authoritativeDefinitions{type, url}` | Link shape only; not tested with datacontract-cli [I] |
| ODRL policy file → DSP Offer schema | Validate against `#/definitions/Offer`, not the root | Yes [F + test]; nested duties unvalidated [F] |
| Overlay keys → cited spec sections | `description` text | No: documentation only [I] |

---

## Watch list

| Item | Status at 2026-12-03 | What would change |
|---|---|---|
| Bitol RFC 0052 (`logicalType: blob`) and 0040 (OOCS) | Open; no vote; no ODCS v3.3.0 approvals ([index][bitol-rfcs]) [F] | Parts of 2, 3 and 9 could become ODCS-native. Still the only Bitol path [I] |
| Bitol RFCs 0062 (signatures), 0065 (OData server type), 0060 (DQ dimensions), 0068 (ODMS) | Open; 0068 proposed 2026-11-19 [F] | 0065 could give OData providers a server link. 0060 might bear on the closed `dimension` enum [I]. 0062 concerns contract documents, not delivered bytes [I] |
| ODRL 3.0 | Workshop consensus July 2026 ([report][odrl-ws]); Digital Policy WG charter draft for 2027-01-01–2028-12-31 ([draft][odrl-charter]); approval after TPAC 2026 unknown [F/S] | Plans OWL + SHACL, so still no JSON Schema [F]. A "Data Spaces Profile" is tentative |
| ISO/IEC 26450 (DSP) | FDIS ballot around 2026-11-04 ([ISO][iso26450]; unreachable) [S] | An ISO number for the Offer schema's source; no concern moves [I] |
| prEN 18235-3 | Public enquiry ended 2026-07-31; deadline 2027-05-01 ([iTeh][pren18235]) [S] | Clause 8 "Data access" or Annex A could pin DCAT-AP, ODRL or DSP profiles that our contract references [I] |
| FHIR Bulk Data 4.0 | Ballot 2026-08-07; final text unknown [F] | Bulk Publish URL immutability firms up concern 6 C-rs, or drops it back to none |
| IETF `draft-ietf-httpapi-idempotency-key-header-09` and `-ratelimit-headers-12` | WG documents, 2026-11-21 and 2026-11-20 [F] | As RFCs, RateLimit headers become declarable in OpenAPI with standard meaning (3); the fingerprint rule gains weight (6). Digest problem types are already in the RFC Editor queue [F] |
| OData 4.02 | CS01 2026-10-20, not an OASIS Standard [F] | Final text for the conditional OData role |
| SPDX 3.1 | 3.1-rc1 2026-01-24; v3.1 docs redirect to v3.1-dev [F] | Removes DatasetPackage minCount restrictions; Python read support may follow. Verdict unlikely to change [I] |
| xRegistry 1.0 | 1.0-rc4 [F] | Final `compatibility` values for the schema-evolution policy |
| OpenLineage DataQualityAssertions 1-2-0 `status`; Iceberg v4 `constraints` | Unreleased; not adopted [F] | A firmer optional emitter; table-level constraints on Iceberg interfaces |

---

## Open leads not examined

- **OASIS OSLC Tracked Resource Set v3.0** (concerns 2, 6). Rolling Plan 2026 lists it in an OASIS block; it "track[s] additions to and removals from a set of resources" [F RP via track 01]. It could model a provider's file catalogue and its changes. Not read.
- **OASIS Data Provenance Standards TC** (concerns 7, 11). Formed in 2025 from a Data & Trust Alliance donation [F RP]. Not read.
- Smaller leads named in the notes:
  - CWA 18125/18245 (usually free from CEN);
  - the DPV ODRL profile;
  - ISO 9075-11 §6.1 "Information Schema digital artifact";
  - ISO/IEC 5259-2 §8.2 reporting fields, which could map to OORS results;
  - the odcr repository;
  - Confluent, Apicurio and Protobuf compatibility rules.

---

## Limits

**Delegated reading.** Research agents wrote all five tracks. This synthesis did not re-fetch any source or spot-check quotes. Every [F] is the track's.

**Unreachable or paywalled, per track:**
- **01:**
  - EUR-Lex returned HTTP 202 with an empty body, so the Data Act was read on a mirror [S-mirror];
  - iso.org (26450) returned 403; standards.cencenelec.eu 500; NEN 406; Rolling Plan 2026 HTML pages 429 (the PDF was used);
  - the EN 18235 texts are paywalled;
  - not read: the EU Frequency NAL terms, the ODRL errata and Profile Best Practices, the DSP best practices, and NGSI-LD, Gaia-X, SIMPL, DSSC and ISO/IEC 38505 texts.
- **02:**
  - iso.org returned 403, so the committee.iso.org mirror was used; the ANSI preview returned 403;
  - ISO 9075-2/-11 normative text is paid, so SQL:2011 rests on a secondary paper [S];
  - the OData JSON error object was not read, so its concern-10 "—" is inference.
- **03:**
  - iso20022.org HTML returned 403 (XSDs were reachable), so BAH definitions are [S];
  - UNECE and GS1 EANCOM returned 403; Eurostat CIRCABC 401; X12 is licensed; CEN SIRI/NeTEx texts are paywalled;
  - not read: DATEX II v3, the SDMX 3.1 Information Model, and the FHIR `BulkPublishManifest` StructureDefinition.
- **04:**
  - iso.org and OBP returned 403 (Cloudflare challenge); ANSI 403; ecma-international.org closed the tunnel mid-exchange;
  - unreachable: ISO 8000-61/-110/-115, ISO/IEC 5259-3/-4/-5, ISO 8601;
  - only front matter and first clauses of the ISO previews were read;
  - not seen: the 25024 Annex E identifier format.
- **05:**
  - the `gh api` scope was refused, so releases, issues and PR discussions were not read;
  - the branch guard kept Bitol feature branches out of reach;
  - a TSC vote recorded only outside the repos would be missed.

**Tested** [F]:
- the DSP Offer schema with `jsonschema` 4.26.0 (track 01);
- OData `csdl.schema.json` against the Core vocabulary (track 02);
- Open Workflow `$defs/retryPolicy` with `Draft202012Validator` (track 02).

All three were tests on the agents' own samples.

**Not tested:**
- the overlay schema end to end, including the YAML `$ref` retrieval;
- datacontract-cli carrying an ODRL file via `authoritativeDefinitions`;
- the DSP schema against real provider offers;
- the Open Workflow `schedule` $def;
- AsyncAPI document validation;
- FHIR logical-model validation in Python;
- Arelle on xBRL-CSV;
- whether `prov` reads PROV-JSONLD;
- the OpenLineage 1-2-0 facet in a client.

**Status dependence.** Three moved cells rest on non-final texts:
- concern 6 refusal (FHIR 4.0 ballot);
- the concern 3 pacing values (RateLimit draft);
- concern 6 request-side wording (Idempotency-Key draft).

**Adoption.** Named adopters were not collected for most candidates. "Proven" rests mainly on publication status, governance and the existence of validators.

---

## Conclusion

The wider sweep moves the boundary of "custom" without shrinking its footprint. Almost every remaining overlay key now has a published value set or definition behind it. What stays custom is no longer *undescribed semantics*. It is *consumer decisions*: which field to trust, how much timing slack to allow, whether to refuse, whose fault a failure is. Standards written from the provider's side state obligations ("SHALL publish at a new URL", "must be the origin timestamp"), not the consumer's response. The overlay schema therefore becomes the place where those decisions are written down and tied to cited definitions, and its `description` fields carry real weight.

Two patterns suggest where to look next. The one structural gain came from a workflow language, not a data standard: retry behaviour is generic execution semantics, so borrowing a single `$def` beat every data-specific candidate. And the domain standards (FHIR, ISO 20022, SDMX, xBRL, transport) proved most valuable as dictionaries, not formats. Further gains are more likely from Bitol RFCs 0052 and 0040, and from finalised drafts (FHIR Bulk 4.0, IETF ratelimit and idempotency), than from adding more standards to the set.

[odcs-cp]: https://github.com/bitol-io/open-data-contract-standard/blob/main/docs/custom-other-properties.md
[odcs-schema-doc]: https://github.com/bitol-io/open-data-contract-standard/blob/main/docs/schema.md
[odcs-dq]: https://github.com/bitol-io/open-data-contract-standard/blob/main/docs/data-quality.md
[odcs-sla]: https://github.com/bitol-io/open-data-contract-standard/blob/main/docs/service-level-agreement.md
[odcs-json]: https://raw.githubusercontent.com/bitol-io/open-data-contract-standard/main/schema/odcs-json-schema-v3.2.0.json
[vendors]: https://github.com/bitol-io/open-data-contract-standard/blob/main/vendors.md
[bitol-rfcs]: https://github.com/bitol-io/tsc/blob/main/rfcs/README.md
[rfc0068]: https://github.com/bitol-io/tsc/blob/main/rfcs/0068-odms.md
[dp-ext]: https://datapackage.org/standard/extensions/
[dp-res]: https://datapackage.org/standard/data-resource/
[dp-td]: https://datapackage.org/standard/table-dialect/
[dp-ts]: https://datapackage.org/standard/table-schema/#missingValues
[oas]: https://spec.openapis.org/oas/v3.2.0.html
[oas-hdr]: https://spec.openapis.org/oas/v3.2.1.html#header-object
[arazzo-fa]: https://github.com/OAI/Arazzo-Specification/blob/main/versions/1.1.0.md#failure-action-object
[oors-res]: https://github.com/bitol-io/open-observability-results-standard/blob/main/docs/results.md
[oors-fund]: https://github.com/bitol-io/open-observability-results-standard/blob/main/docs/fundamentals.md
[ow-retry]: https://github.com/serverlessworkflow/specification/blob/main/dsl-reference.md#retry
[ow-sched]: https://github.com/serverlessworkflow/specification/blob/main/dsl-reference.md#schedule
[ow-err]: https://github.com/serverlessworkflow/specification/blob/main/dsl-reference.md#standard-error-types
[odrl-model]: https://www.w3.org/TR/odrl-model/
[odrl-vocab]: https://www.w3.org/TR/odrl-vocab/
[odrl-anon]: https://www.w3.org/TR/odrl-vocab/#x4-4-4-anonymize
[odrl-del]: https://www.w3.org/TR/odrl-vocab/#x4-4-11-delete
[odrl-elapsed]: https://www.w3.org/TR/odrl-vocab/#x4-5-9-elapsed-time
[odrl-dt]: https://www.w3.org/TR/odrl-vocab/#x4-5-6-datetime
[odrl-count]: https://www.w3.org/TR/odrl-vocab/#x4-5-5-count
[odrl-refine]: https://www.w3.org/TR/odrl-model/#x2-5-5-refinement-property-with-an-asset-collection
[odrl-json]: https://www.w3.org/TR/odrl-vocab/#x5-2-json-ld
[odrl-charter]: https://w3c.github.io/odrl/w3c-wg-draft-charter-2026/dpwg-draft-charter.html
[odrl-ws]: https://www.w3.org/2026/ODRLWS/report.html
[ods]: https://w3c.github.io/odrl/profile-dataspaces/
[dsp-repo]: https://github.com/eclipse-dataspace-protocol-base/DataspaceProtocol
[dsp-spec]: https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2
[dsp-transfer]: https://github.com/eclipse-dataspace-protocol-base/DataspaceProtocol/blob/main/specifications/transfer/transfer.process.protocol.md
[iso26450]: https://www.iso.org/standard/93502.html
[pren18235]: https://standards.iteh.ai/catalog/standards/sist/8c48fb7c-f625-4512-a0ed-663ad7e487ee/osist-pren-18235-3-2026
[rp2026]: https://interoperable-europe.ec.europa.eu/sites/default/files/custom-page/attachment/2026-03/cnect_rollingplan_ict_2026_spr_pr1.pdf
[rp2021]: https://interoperable-europe.ec.europa.eu/collection/rolling-plan-ict-standardisation/big-data-open-data-and-public-sector-information
[dcatap-cv]: https://semiceu.github.io/DCAT-AP/releases/3.0.1/#controlled-vocs
[mobility]: https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/1.1.0/index.html
[duv]: https://www.w3.org/TR/vocab-duv/
[fpml]: https://www.fpml.org/spec/coding-scheme/fpml-schemes.html
[dfdl]: https://ogf.org/documents/GFD.240.pdf
[bagit-prof]: https://bagit-profiles.github.io/bagit-profiles-specification/
[rfc5005]: https://www.rfc-editor.org/rfc/rfc5005#section-2
[gtfsrt]: https://gtfs.org/documentation/realtime/reference/
[rfc5545]: https://www.rfc-editor.org/rfc/rfc5545#section-3.3.10
[rfc9530]: https://www.rfc-editor.org/rfc/rfc9530
[rfc9110-155]: https://www.rfc-editor.org/rfc/rfc9110#section-15.5
[rfc9110-156]: https://www.rfc-editor.org/rfc/rfc9110#section-15.6
[rfc9110-ra]: https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3
[rfc9110-lm]: https://www.rfc-editor.org/rfc/rfc9110#section-8.8.2
[rfc9457]: https://www.rfc-editor.org/rfc/rfc9457#section-4.2
[iana-pt]: https://www.iana.org/assignments/http-problem-types/http-problem-types.xml
[digest-pt]: https://www.ietf.org/archive/id/draft-ietf-httpapi-digest-fields-problem-types-06.txt
[idem]: https://www.ietf.org/archive/id/draft-ietf-httpapi-idempotency-key-header-09.txt
[ratelimit]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.txt
[ce-id]: https://github.com/cloudevents/spec/blob/main/cloudevents/spec.md#id
[ce-seq]: https://github.com/cloudevents/spec/blob/main/cloudevents/extensions/sequence.md
[ce-rt]: https://github.com/cloudevents/spec/blob/main/cloudevents/extensions/recordedtime.md
[ce-dc]: https://github.com/cloudevents/spec/blob/main/cloudevents/extensions/data-classification.md
[dct-valid]: https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/valid/
[sdo-vf]: https://schema.org/validFrom
[sdo-vt]: https://schema.org/validThrough
[jsonschema]: https://json-schema.org/draft/2020-12/json-schema-validation
[sql2011]: https://sigmodrecord.org/publications/sigmodRecord/1209/pdfs/07.industry.kulkarni.pdf
[sdmx-rest]: https://raw.githubusercontent.com/sdmx-twg/sdmx-rest/master/doc/data.md
[sdmx-json]: https://raw.githubusercontent.com/sdmx-twg/sdmx-json/master/data-message/docs/1-sdmx-json-field-guide.md
[sdmx-msg]: https://raw.githubusercontent.com/sdmx-twg/sdmx-ml/master/schemas/SDMXMessage.xsd
[fhir-manifest]: https://hl7.org/fhir/uv/bulkdata/en/export.html#response---output-manifest
[fhir-query]: https://hl7.org/fhir/uv/bulkdata/en/export.html#query-parameters
[fhir-status]: https://hl7.org/fhir/uv/bulkdata/en/export.html#bulk-data-status-request
[fhir-publish]: https://hl7.org/fhir/uv/bulkdata/4.0.0-202609-ballot/en/publish.html#response---manifest
[fhir-lm]: https://hl7.org/fhir/uv/bulkdata/4.0.0-202609-ballot/StructureDefinition-BulkDataManifest.json
[bah]: https://www.iso20022.org/sites/default/files/documents/messages/head/schemas/head.001.001.04.xsd
[bah-lynx]: https://www.payments.ca/sites/default/files/lynx_business_application_header_head.001.pdf
[pain001]: https://www.iso20022.org/sites/default/files/documents/messages/pain/schemas/pain.001.001.12.xsd
[xbrlcsv]: https://www.xbrl.org/Specification/xbrl-csv/REC-2021-10-13+errata-2023-04-19/xbrl-csv-REC-2021-10-13+corrected-errata-2023-04-19.html
[ddicdi]: https://docs.ddialliance.org/DDI-CDI/1.0/model/FieldLevelDocumentation/
[ddil]: https://ddialliance.org/Specification/DDI-Lifecycle/3.3/XMLSchema/physicalinstance.xsd
[gtfs-practices]: https://gtfs.org/documentation/schedule/reference/#dataset-publishing-general-practices
[siri]: https://github.com/SIRI-CEN/SIRI
[siri-vm]: https://raw.githubusercontent.com/SIRI-CEN/SIRI/v2.3/xsd/siri_vehicleMonitoring_service.xsd
[netex-pub]: https://raw.githubusercontent.com/NeTEx-CEN/NeTEx/master/xsd/NeTEx_publication.xsd
[netex-ver]: https://raw.githubusercontent.com/NeTEx-CEN/NeTEx/master/xsd/netex_framework/netex_responsibility/netex_version_support.xsd
[iceberg-snap]: https://iceberg.apache.org/spec/#snapshots
[iceberg-man]: https://iceberg.apache.org/spec/#manifests
[iceberg-lineage]: https://iceberg.apache.org/spec/#row-lineage
[ds-file]: https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md#file
[ds-cdf]: https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md#read-change-data-feed-from-a-table
[parquet]: https://github.com/apache/parquet-format/blob/master/src/main/thrift/parquet.thrift#L1422
[graphql-err]: https://spec.graphql.org/September2026/#sec-Errors
[otel-cicd]: https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/model/cicd/registry.yaml
[otel-rec]: https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/docs/general/recording-errors.md
[ol-dq]: https://openlineage.io/spec/facets/1-2-0/DataQualityAssertionsDatasetFacet.json
[ol-test]: https://raw.githubusercontent.com/OpenLineage/OpenLineage/main/spec/facets/TestRunFacet.json
[ol-in]: https://raw.githubusercontent.com/OpenLineage/OpenLineage/main/spec/facets/InputStatisticsInputDatasetFacet.json
[iso8000-8]: https://cdn.standards.iteh.ai/samples/60805/be8fc414189e4e4b8383282034f68746/ISO-8000-8-2015.pdf
[iso25024]: https://www.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25024{ed1.0}en.pdf
[iso5259-2]: https://vde-verlag.de/iec-normen/preview-pdf/info_isoiec5259-2{ed1.0}en.pdf
[spdx-tlp]: https://raw.githubusercontent.com/spdx/spdx-3-model/3.0.1/model/Dataset/Vocabularies/ConfidentialityLevelType.md
[spdx-301]: https://spdx.github.io/spdx-spec/v3.0.1/model/Dataset/Classes/DatasetPackage/
[cyclonedx]: https://cyclonedx.org/docs/1.7/json/
[croissant]: https://raw.githubusercontent.com/mlcommons/croissant/main/docs/croissant-spec-1.1.md
[prov-jsonld]: https://www.w3.org/submissions/prov-jsonld/
[asyncapi-schemas]: https://github.com/asyncapi/spec-json-schemas
[odata-401]: https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html
[odata-402-ver]: https://docs.oasis-open.org/odata/odata/v4.02/odata-v4.02-part1-protocol.html#ModelVersioning
[xreg]: https://github.com/xregistry/spec/blob/main/core/spec.md#compatibility-attribute
[dpds]: https://github.com/opendatamesh-initiative/odm-specification-dpdescriptor/blob/main/docs/site/specifications/dpds/1.0.0.md
[lfodps]: https://opendataproducts.org/v4.2/
[fowler]: https://martinfowler.com/articles/data-contracts.html
