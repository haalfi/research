# Data-space, usage-policy and EU interoperability standards as candidates for the consumer-side contract set

Track 01 of "Consumer-side data interface contracts extended". Access date for all sources: 2026-12-03.
Labels: [F] first-hand spec text (or code I ran), [S] secondary, [I] inference.
Concern numbers and coverage classes (N native, SE standardised extension, C custom, — none) follow `briefs/Consumer-side data interface contracts.md`.
Baseline used for "improves the set": first report §6 and "Effect on the recommended set" in the verified report. There, concern 8 (redaction action) and the timing parts of 3/4 are custom.

## Q1. W3C ODRL 2.2 (Information Model + Vocabulary & Expression), profiles and 2024–2026 work

### Takeaway
ODRL 2.2 gives standard *action semantics* for concern 8: `anonymize` and `delete` as duties, with `elapsedTime`/`dateTime` constraints for retention. ODRL itself publishes no JSON Schema. The DSP 2025-1 JSON Schema for ODRL policies can validate the policy structure, but leaves actions and left operands as free strings. ODRL's temporal constraints restrict when an assignee may *exercise an action*. They do not model provider cadence, deadlines or a contract's valid time, so concerns 1, 3 and 4 do not improve.

### Cited Findings
**Profile**
- Version/date: ODRL Information Model 2.2 and ODRL Vocabulary & Expression 2.2 are both W3C Recommendations of 15 February 2018, from the Permissions & Obligations Expression (POE) WG. An errata page is linked [F] — [model](https://www.w3.org/TR/odrl-model/), [vocab](https://www.w3.org/TR/odrl-vocab/).
- Cadence: no new Recommendation since 2018 [F, same pages]. A **draft** "Digital Policy Working Group" charter proposes the ODRL 3.0 work. It runs from 2027-01-01 to 2028-12-31. Its "ODRL 3.0 Semantic Model" is "expressed in OWL, and validated by a SHACL Profile", with expected completion Q4 2027. Further deliverables are Vocabulary and Registry (Q4 2027), Profile Declaration (Q1 2028), Conformance Evaluation, and Architecture and Protocols. Tentative deliverables are a Market Data Profile and an "ODRL Data Spaces Profile" [F draft charter] — [charter](https://w3c.github.io/odrl/w3c-wg-draft-charter-2026/dpwg-draft-charter.html). The charter is a draft. I found no evidence that it was approved (it was to be presented at TPAC, 26–30 Oct 2026 [S search]).
- The W3C Workshop on the Future of ODRL (London, 20–21 July 2026) reached "consensus to establish a new W3C ODRL Working Group set to work on ODRL 3.0" [F] — [report](https://www.w3.org/2026/ODRLWS/report.html).
- Serialisations: RDF in any syntax (§5.1), and JSON-LD with the context `http://www.w3.org/ns/odrl.jsonld` (§5.2). An XML encoding is non-normative (§5.3). **No JSON Schema is defined** [F] — [vocab §5.2](https://www.w3.org/TR/odrl-vocab/#x5-2-json-ld).
- ODRL's own validation needs an RDF stack. The 3.0 plan keeps OWL + SHACL [F charter].
- Python tooling: PyPI has no package named `odrl`, `pyodrl`, `odrl-py`, `odrlpy` or `odrl-tools` [F PyPI JSON API, 2026-12-03]. Generic libraries exist: rdflib 7.6.0 (2026-02-13), pySHACL 0.40.2 (2026-10-28) and PyLD 3.3.0 (2026-09-02) [F PyPI]. ODRL SHACL shape sets (e.g. ODRL-shape) are community work. A 2025 thread on the public-odrl list says none covers all use cases [S] — [list](https://lists.w3.org/Archives/Public/public-odrl/2025Feb/0013.html). A 2025 CEUR paper describes an ODRL validator shipped as npm packages, not Python [S] — [paper](https://ceur-ws.org/Vol-4327/paper6.pdf).
- Adoption: the draft charter claims adoption by JPEG Trust as the default policy language, and in data spaces [F charter text; claim itself S]. The Rolling Plan 2026 says "ODRL is used to express usage constraints in data exchange" (Gaia-X context) [F RP] — [RP 2026 PDF](https://interoperable-europe.ec.europa.eu/sites/default/files/custom-page/attachment/2026-03/cnect_rollingplan_ict_2026_spr_pr1.pdf). DSP 2025-1 uses ODRL for all policies (Q2).

**Spec facts relevant to the concerns [F]**
- A Policy MUST have a `uid`. It MUST have at least one `permission`, `prohibition` or `obligation`. An obligation-only policy is therefore legal in ODRL — [model §2.1](https://www.w3.org/TR/odrl-model/#x2-1-policy-class).
- A Duty is "the obligation to exercise an action". It may carry `target`, `assigner`, `assignee` and `consequence` — [model §2.6.3](https://www.w3.org/TR/odrl-model/#x2-6-3-duty-class).
- An AssetCollection `refinement` selects member assets, e.g. specific metadata fields — [model §2.5.5](https://www.w3.org/TR/odrl-model/#x2-5-5-refinement-property-with-an-asset-collection).
- `anonymize`: "To anonymize all or parts of the Asset", e.g. to remove identifying particulars — [vocab §4.4.4](https://www.w3.org/TR/odrl-vocab/#x4-4-4-anonymize).
- `delete`: "To permanently remove all copies of the Asset after it has been used". The note says to "use a constraint to define under which conditions" — [vocab §4.4.11](https://www.w3.org/TR/odrl-vocab/#x4-4-11-delete).
- `archive`: "To store the Asset (in a non-transient form)"; temporal constraints may apply — [vocab §4.4.5](https://www.w3.org/TR/odrl-vocab/#x4-4-5-archive).
- `dateTime`: "date … of exercising the action of the Rule", xsd:date/dateTime — [vocab §4.5.6](https://www.w3.org/TR/odrl-vocab/#x4-5-6-datetime).
- `elapsedTime`: "continuous elapsed time period which may be used for exercising of the action", xsd:duration — [§4.5.9](https://www.w3.org/TR/odrl-vocab/#x4-5-9-elapsed-time).
- `delayPeriod`: "time delay period prior to exercising the action", combinable via `andSequence` — [§4.5.7](https://www.w3.org/TR/odrl-vocab/#x4-5-7-delay-period).
- `timeInterval`: "recurring period of time before the next execution", xsd:duration, only `eq` — [§4.5.29](https://www.w3.org/TR/odrl-vocab/#x4-5-29-recurring-time-interval).
- `event`: "identified event setting a context for exercising the action" — [§4.5.10](https://www.w3.org/TR/odrl-vocab/#x4-5-10-event).
- `count`: "Numeric count of executions of the action" — [§4.5.5](https://www.w3.org/TR/odrl-vocab/#x4-5-5-count).
- `policyUsage`: the time the rule is exercised, as a right operand — [§4.6.1](https://www.w3.org/TR/odrl-vocab/#x4-6-1-policy-rule-usage).
- Policy metadata SHOULD use DC terms: `issued`, `modified`, `replaces`, `isReplacedBy`. `isReplacedBy` voids the old policy — [model §2.8](https://www.w3.org/TR/odrl-model/#x2-8-policy-metadata).
- Profiles: the ODRL CG published "ODRL V2.2 Profile Best Practices" (CG Final Report, 2024-08-08) [S search; not read] — [report](https://www.w3.org/community/reports/odrl/CG-FINAL-profile-bp-20240808.html).
- The CG draft "ODRL Profile: Data Spaces" (ODS, UPM) defines actions such as Query, Publish, Train, Anonymize, Transform, Kill_job and roles Provider/Consumer. The draft still contains "[cite: 1]" artefacts [F], so it is immature — [ODS draft](https://w3c.github.io/odrl/profile-dataspaces/).

**Per-concern table (ODRL 2.2)**

| # | Class | What | Spec section | Label |
|---|---|---|---|---|
| 1 | — (no change) | `dateTime` constrains a rule's exercise, not a document's valid time. `dc:issued`/`dc:replaces` give issue time and supersession only, which DCMI already covers | [vocab §4.5.6](https://www.w3.org/TR/odrl-vocab/#x4-5-6-datetime), [model §2.8](https://www.w3.org/TR/odrl-model/#x2-8-policy-metadata) | F / I |
| 3 | — (no change) | `timeInterval`, `delayPeriod` and `dateTime` are durations or instants for the *assignee's* action. No timing tolerance, anchor time or calendar | [§4.5.29](https://www.w3.org/TR/odrl-vocab/#x4-5-29-recurring-time-interval), [§4.5.7](https://www.w3.org/TR/odrl-vocab/#x4-5-7-delay-period) | F / I |
| 4 | — (no change) | No model for provider offer cadence or deadline. `event` is a named period with no calendar semantics. A provider duty (`assigner`) is expressible but meaningless in a contract the provider never sees | [§4.5.10](https://www.w3.org/TR/odrl-vocab/#x4-5-10-event), [model §2.6.3](https://www.w3.org/TR/odrl-model/#x2-6-3-duty-class) | F / I |
| 5 | — | `count` counts total executions, not retries per delivery | [§4.5.5](https://www.w3.org/TR/odrl-vocab/#x4-5-5-count) | F / I |
| 8 | **SE (partial)**, up from C | Action semantics `anonymize` / `delete` as duties, retention via `elapsedTime`, field selection via AssetCollection `refinement`. Which fields, and the redaction method (hash, drop, mask), stay ours: left operands for metadata fields are not defined | [§4.4.4](https://www.w3.org/TR/odrl-vocab/#x4-4-4-anonymize), [§4.4.11](https://www.w3.org/TR/odrl-vocab/#x4-4-11-delete), [model §2.5.5](https://www.w3.org/TR/odrl-model/#x2-5-5-refinement-property-with-an-asset-collection) | F (semantics) / I (fit) |
| 2, 6, 7, 9, 10, 11 | — | Not modelled. ODRL is a rights language | vocab §4 (actions and left operands examined) | F |

### Inferences
- [I] For concern 8, ODRL is the only published vocabulary found that names the *action* (anonymise/delete) rather than a label (ODCS `classification`, CloudEvents `data-classification`). This is a real but partial improvement: it standardises the verb, not the field list or the method.
- [I] A one-sided contract can hold an ODRL policy with ourselves as assignee. A `Set` with no parties is legal ODRL (§2.1). The DSP JSON Schema, however, only accepts `Offer`/`Agreement` (see Q2).
- [I] The cheapest use is "custom, with standardised values": the overlay's redaction key takes ODRL action IRIs (`odrl:anonymize`, `odrl:delete`) and an `xsd:duration` retention. A full ODRL policy document pays off only if usage restrictions and retention must also be recorded.

### Gaps
- I did not find whether the Digital Policy WG charter was approved after TPAC 2026.
- I did not read the ODRL errata page or the 2024 Profile Best Practices report.
- DPV's ODRL profile was not examined (time budget).
- No maintained Python ODRL validator was found. A SHACL route would need community shapes plus pySHACL.

## Q2. Eclipse Dataspace Protocol (DSP)

### Takeaway
DSP 2025-1 is stable, Eclipse-governed and in ISO/IEC transposition. It ships **JSON Schemas (draft 2019-09)** for every message, including an ODRL policy profile that Python `jsonschema` can use directly. That schema is the only JSON Schema for ODRL found. For a one-sided contract, only that policy schema and the push/pull transfer-type terms are reusable. The catalogue, negotiation and transfer state machines need a provider-side connector, which our providers do not run.

### Cited Findings
**Profile**
- Version: "Dataspace Protocol 2025-1 … a release of the specification and considered to be stable. Further changes shall not affect conformity" [F]. Tags include `2025-1`, `2025-1-err1` and `2025-1-err2`. `latestVersion` is `.../DataspaceProtocol/2025-1-err2` [F]. Repo HEAD is 8c20a5b, 2026-09-11, licence Apache 2.0 [F git] — [repo](https://github.com/eclipse-dataspace-protocol-base/DataspaceProtocol) (cloned), [spec](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2).
- Governance: versions 0.8 and 2024-1 were made under IDSA. Later versions are made in the Eclipse Dataspace Protocol project / Eclipse Dataspace Working Group [F README].
- Formal standardisation: on 2 Dec 2025 the Eclipse Foundation announced that DSP and the Decentralized Claims Protocol would be submitted via the ISO/IEC JTC 1 PAS process. It is liaising with CEN-CLC/JTC 25 and SC 38/WG 6 [F press release] — [Eclipse newsroom](https://newsroom.eclipse.org/news/announcements/eclipse-dataspace-working-group-edwg-advances-two-open-protocols-toward-global).
- ISO lists it as ISO/IEC FDIS 26450 "Information technology — Eclipse Dataspace Protocol (DSP)", with an FDIS ballot around 2026-11-04 [S search]. iso.org returned 403, so this is unreachable first-hand — [ISO 26450](https://www.iso.org/standard/93502.html).
- Cadence: 2024-1, then 2025-1 with two errata in about 18 months [F tags].
- Scope [F] — [scope.md](https://github.com/eclipse-dataspace-protocol-base/DataspaceProtocol/blob/main/specifications/common/scope.md):
  - catalogues "reusing terminology from DCAT 3";
  - policies "reusing terminology from ODRL";
  - agreements "electronically negotiated";
  - "This document does not apply to the Data Transfer Protocol".
- Profiles of DCAT and ODRL "are not separate artifacts but implicitly contained in the JSON schemas" [F introduction.md].
- Tooling: 25 JSON Schemas under `artifacts/src/main/resources/{catalog,negotiation,transfer,common}`, `$id` `https://w3id.org/dspace/2025/1/...` [F].
  - Python: `edc-client` 1.1.0 (2026-10-19) is a client for the EDC management API, not a DSP validator [F PyPI].
  - No DSP Python package exists under the obvious names [F PyPI].
- Adoption: the Eclipse release calls DSP "the base layer for technical interoperability across dataspace catalogues, contracts, and data planes" [F press text; S as adoption evidence]. prEN 18235-3 Annex A reportedly cites "the Eclipse Dataspace Protocol" as an implementation example [S iTeh summary] — [iTeh](https://standards.iteh.ai/catalog/standards/sist/8c48fb7c-f625-4512-a0ed-663ad7e487ee/osist-pren-18235-3-2026). I did not verify the EDC, Catena-X or Gaia-X usage first-hand.

**Policy schema facts [F, `negotiation/contract-schema.json` read and run]**
- Structure: `Policy` = oneOf `MessageOffer` | `Offer` | `Agreement`. `PolicyClass` has `@id` (required), `profile`, and `permission`/`prohibition`/`obligation` arrays (minItems 1).
- `Rule` = `action` (string, required) plus `constraint[]`.
- `AtomicConstraint` requires `leftOperand` (string), `operator` and `rightOperand` (string | object | array). `LogicalConstraint` = `and` | `andSequence` | `or` | `xone`.
- `Operator` enum: eq, gt, gteq, lteq, hasPart, isA, isAllOf, isAnyOf, isNoneOf, isPartOf, lt, `term-lteq`, neq. `term-lteq` is not an ODRL 2.2 operator.
- No `additionalProperties: false` anywhere. Actions and left operands are free strings.
- **Stricter than ODRL:** `Offer`/`Agreement` require `permission` or `prohibition`, so an obligation-only policy fails. `@type` is const `Offer` or `Agreement`, so ODRL `Set` is rejected. `Agreement` requires `target`, `assigner` and `assignee`.
- Run with jsonschema 4.26.0 (my script, not maintainer tooling):
  - An Offer with `permission use` (dateTime lteq) and `obligation delete` (elapsedTime eq P90D) is **valid** against `#/definitions/Offer`.
  - Operator `within` is **rejected**.
  - An obligation-only Offer is **rejected**.
  - Extra keys in a duty (`consequence`, `x-foo`) are **accepted, unvalidated**.
  - Against the **root** schema, a target-less Offer fails because it matches both `Offer` and `MessageOffer` in a `oneOf`. Validate against `#/definitions/Offer`.

**Catalogue and transfer facts [F]**
- Dataset: `hasPolicy` (≥1 Offer) and `distribution` (≥1) are required. Distribution requires `format` (string) and `accessService`. DataService requires `endpointURL` — [catalog.protocol.md](https://github.com/eclipse-dataspace-protocol-base/DataspaceProtocol/blob/main/specifications/catalog/catalog.protocol.md), `catalog/dataset-schema.json`.
- Transfer types: "push" means the provider's data plane initiates sending to a consumer endpoint. "pull" means the consumer's data plane retrieves from a provider endpoint. Data is "finite" or "non-finite", the latter for "streams or an API endpoint" — [transfer.process.protocol.md §Data Transfer Types](https://github.com/eclipse-dataspace-protocol-base/DataspaceProtocol/blob/main/specifications/transfer/transfer.process.protocol.md).
- `DataAddress` = `endpointType` (required), `endpoint`, `endpointProperties[{name,value}]` [F `transfer/data-address-schema.json`].
- Transfer states are REQUESTED, STARTED, SUSPENDED, COMPLETED and TERMINATED [F transfer.process.protocol.md].

**Per-concern table (DSP 2025-1)**

| # | Class | What | Spec section | Label |
|---|---|---|---|---|
| 3 | C with standardised values (partial) | "push"/"pull" says who initiates. Durations and tolerance are absent | transfer.process.protocol.md §Data Transfer Types | F / I |
| 8 | SE (partial): validation structure | JSON Schema for an ODRL policy block. Action/leftOperand values are unconstrained, and duties under a permission are unvalidated | `negotiation/contract-schema.json` | F (run) |
| 9 | — (overlap) | `Distribution.format` is a free string. ODCS/Table Dialect already own the shape | `catalog/dataset-schema.json` | F |
| 11 | — (overlap) | TransferProcess states describe a negotiated transfer, not what a run read. OORS stays | transfer.process.protocol.md §States | F / I |
| 1, 2, 4, 5, 6, 7, 10 | — | Not modelled. DSP defines no SLA, timing, integrity or identity fields | catalog, negotiation and transfer specs examined | F |

### Inferences
- [I] A one-sided consumer contract can reuse two things: (a) `contract-schema.json#/definitions/Offer` as the published JSON Schema for an ODRL policy file; (b) the push/pull and finite/non-finite terms as referenced value semantics for transport (SFTP drop = push, HTTP GET = pull).
- [I] Catalogue, negotiation, `dspace:` messages and `DataAddress` add nothing: they describe a live protocol exchange with a provider connector. `DataAddress` overlaps ODCS `servers`.
- [I] Using DSP's Offer schema means writing the redaction policy as `permission: use` with a nested `duty: anonymize`, or as permission plus top-level `obligation`. The nested duty is not schema-checked. A small org schema that `$ref`s the DSP Offer and adds an enum of allowed actions and left operands would close that gap. That schema is custom glue.

### Gaps
- I could not reach the ISO 26450 page (403). Its FDIS or publication status is [S] only.
- I did not verify first-hand the adoption figures for EDC, Catena-X or Gaia-X.
- I did not read the DSP Best Practices repository.

## Q3. EU Data Act Art. 33 and 36, M/614 and CEN-CLC/JTC 25 deliverables

### Takeaway
Art. 33 obliges *participants offering data in data spaces*, and Art. 36 obliges *vendors of smart contracts*. Neither applies to our one-sided consumer contracts. Neither defines a format. The harmonised standards under M/614 (EN 18235 series) set requirements and evaluation criteria, not schemas. Part 1 was published in March 2026 and Part 3 was in public enquiry mid-2026. None is usable now as a validated artefact for any of the 11 concerns.

### Cited Findings
- EUR-Lex (all CELEX/ELI URLs) returned HTTP 202 with an empty body, so it is **unreachable**. The article text was read on the Springlex mirror of OJ L 2023/2854 [S-mirror] — [Art. 33](https://www.springlex.eu/en/packages/data-act/data-act-regulation/article-33/), [Art. 36](https://www.springlex.eu/en/packages/data-act/data-act-regulation/article-36/). The Art. 33(1) wording matches the verbatim quote in Rolling Plan 2026 §3.1.3 (A.1) [F RP].
- Art. 33(1) applies to "Participants in data spaces that offer data or data services to other participants". It requires:
  - (a) "dataset content, use restrictions, licences, data collection methodology, data quality and uncertainty … in a machine-readable format";
  - (b) "data structures, data formats, vocabularies, classification schemes, taxonomies and code lists … in a publicly available and consistent manner";
  - (c) "technical means to access the data, such as APIs, and their terms of use and quality of service";
  - (d) "the means to enable the interoperability of tools for automating the execution of data sharing agreements, such as smart contracts".
  
  Presumption of conformity comes via harmonised standards in the OJ, with delegated acts and common specifications as fallback [S-mirror].
- Art. 36(1) obliges "the vendor of an application using smart contracts" to ensure robustness and access control, safe termination and interruption, data archiving and continuity (auditability), access control, and consistency with the data sharing agreement. It also requires a conformity assessment and an EU declaration of conformity [S-mirror].
- M/614: CEN and CENELEC accepted the request on 7 July 2025. ESOs will deliver "seven European standardization deliverables": "four European Standards – two of which are intended for citation in the OJEU – as well as three Technical Specifications". JTC 25 leads five [F CEN news] — [CEN](https://www.cencenelec.eu/news-events/news/2025/brief-news/2025-07-11-data-act-standardization-request/).
- Rolling Plan 2026 lists the request's five elements [F RP §3.1.3 A.2]:
  1. trusted data transaction hEN(s) to "demonstrate conformity with … Article 33";
  2. data catalogue implementation framework TS;
  3. semantic assets implementation framework TS;
  4. data governance EN for data space participants;
  5. maturity model TS.
  
  ETSI is developing "two ENs … in co-operation with CEN/CENELEC JTC25": EN 303 760 "Guidelines Semantic Interoperability" and EN 304 199 "Guidelines for Data Catalogue Framework" [F RP §3.1.3 C.1].
- JTC 25 was established in Sept 2024. WG 2 covers Dataspaces and WG 3 Data Management and Governance (data quality, metadata). Inputs are CWA 18125 (Trusted Data Transaction) and CWA 18245 (Part 2: Trustworthiness requirements) [F RP]. The JTC 25 work-programme page (standards.cencenelec.eu) returned HTTP 500, so it is unreachable.
- Status as of 2026-12-03:
  - EN 18235-1:2026 (terminology, concepts and mechanisms), made available 25 Mar 2026 [S Dawex] — [Dawex](https://www.dawex.com/en/news/trusted-data-transaction-part-1-now-a-european-standard).
  - Part 2 (trustworthiness requirements), deadline 1 Nov 2026 [S Dawex]. A NEN listing "NEN-EN 18235-2:2026" appeared in search, but the page returned 406, so it is unverified.
  - prEN 18235-3 (interoperability requirements), deadline 1 May 2027 [S Dawex]. The iTeh catalogue shows stage 4020 Public enquiry, enquiry end 31 Jul 2026 [S catalogue].
- prEN 18235-3 sample pages (iTeh preview; publisher text, draft) [F draft excerpt]:
  - Scope mirrors Art. 33(1)(a)–(d).
  - The only normative reference is EN 18235-1:2026.
  - Clauses: 6 Data product description, 7 Data model description, 8 Data access, 9 Automated negotiation and execution of data sharing contracts. Each has Objectives / Requirements / Evaluation criteria.
  - "policy: set of rules related to a particular purpose" [SOURCE: prEN 18235-2].
  
  Annex A reportedly names DIDs, RDF, ODRL, VCs, JWT, OID4VC and Eclipse DSP as implementation examples [S iTeh summary].

| # | Class | What | Source | Label |
|---|---|---|---|---|
| 8, 10 | — | Art. 33(1)(a)/(c) ask providers to *describe* use restrictions and QoS. No structure is given | Art. 33(1) | S-mirror |
| all | — | EN 18235 sets requirements and evaluation criteria, not a schema or vocabulary | prEN 18235-3 contents | F draft / I |

### Inferences
- [I] The Data Act moves nothing in the matrix. It is a *demand signal* that providers in data spaces will publish machine-readable usage terms and access descriptions, most likely as DCAT(-AP) catalogues with ODRL policies over DSP. A consumer contract could then *reference* such provider artefacts instead of transcribing them.
- [I] Watch prEN 18235-3 clause 8 "Data access" (terms of use, QoS) and the data catalogue TS. If they normatively pin DCAT-AP/ODRL/DSP profiles, those profiles become the provider-side counterpart our contract references.

### Gaps
- The EUR-Lex official text is unreachable here.
- The EN 18235 texts are paywalled. Part 2's publication is unverified.
- I found no number or status for the catalogue, semantic-asset and maturity TSs or the governance EN.
- CWA 18125/18245 were not read; CWAs are usually free from CEN, so this is a lead.

## Q4. DCAT-AP 3.x and its family (HVD, StatDCAT-AP, GeoDCAT-AP, mobilityDCAT-AP)

### Takeaway
DCAT-AP 3.0.1 is current; the 3.0.2 draft is linked. Beyond DCAT 3 it adds cardinalities, mandatory EU controlled vocabularies (the Frequency NAL for `dct:accrualPeriodicity`) and a checksum format rule. Its validation artefacts are a JSON-LD context and SHACL only, with **no JSON Schema**. The earlier "borrow term meanings, do not add RDF stack" verdict on DCAT stands. Two items are useful as **value sets** only: the EU Frequency NAL (concern 4, coarse cadence label) and mobilityDCAT-AP's push/pull communication-method vocabulary (concern 3).

### Cited Findings
- Version: DCAT-AP 3.0.1 (© 2024). The landing page links the 3.0.1 release, a "3.0.2" draft and "3.0.1-hvd" [F] — [index](https://semiceu.github.io/DCAT-AP/). Git tags reach `3.0.1`; repo HEAD is 2026-06-16 [F git].
- Governance: SEMIC action within Interoperable Europe [F] — [3.0.1](https://semiceu.github.io/DCAT-AP/releases/3.0.1/).
- 3.0.1 changes vs 3.0.0: `dct:rights` relaxed to 0..n, `dcat:spatialResolution` 0..n, `dcat:byteSize` SHACL range fixed to `xsd:nonNegativeInteger` [F CHANGELOG].
- Release artefacts in `releases/3.0.1/`: `context/dcat-ap.jsonld`, `shacl/dcat-ap-SHACL.ttl`, `shacl/ranges.ttl`, html, EAP model. **No JSON Schema** anywhere in the repo's release folders [F, `find` on clone].
- Distribution (all [F] — [§Distribution](https://semiceu.github.io/DCAT-AP/releases/3.0.1/#Distribution.accessURL)):
  - access URL 1..*;
  - `availability` 0..1, "how long it is planned to keep the Distribution available";
  - byte size 0..1;
  - checksum 0..1, "related to the downloadURL";
  - `has policy` 0..1, "the policy expressing the rights … if using the ODRL vocabulary" — [#Distribution.haspolicy](https://semiceu.github.io/DCAT-AP/releases/3.0.1/#Distribution.haspolicy).
- Checksum: algorithm 1 and checksum value 1, `xsd:hexBinary`, "A lower case hexadecimal encoded digest value" [F] — [#Checksum](https://semiceu.github.io/DCAT-AP/releases/3.0.1/#Checksum).
- Controlled vocabularies that "MUST be used" include `dct:accrualPeriodicity` (Dataset, Dataset Series) with the "EU Vocabularies Frequency Named Authority List", `dcat:mediaType` with IANA, `dct:format` with the EU File Type NAL, and `adms:status` with Distribution Status. `dcatap:availability` takes the Distribution availability vocabulary [F] — [#controlled-vocs](https://semiceu.github.io/DCAT-AP/releases/3.0.1/#controlled-vocs).
- Dataset `frequency` 0..1 [F] — [#Dataset.frequency](https://semiceu.github.io/DCAT-AP/releases/3.0.1/#Dataset.frequency). Temporal resolution exists on Dataset and Distribution [F anchors].
- Ecosystem section lists DCAT-AP HVD (3.0.0-hvd), GeoDCAT-AP 3.0.0, StatDCAT-AP and mobilityDCAT-AP 1.1.0 [F] — [#dcat-ap-ecosystem](https://semiceu.github.io/DCAT-AP/releases/3.0.1/).
- DCAT-AP HVD:
  - applicable legislation = ELI of the HVD IR;
  - new `HVD category`;
  - QoS is "part of the generic documentation of a Data Service";
  - the publisher "provides OpenAPI technical documentation and an SLA" in the example [F] — [HVD](https://semiceu.github.io/DCAT-AP/releases/3.0.0-hvd/).
  
  It adds nothing structured for concerns 4/10.
- mobilityDCAT-AP 1.1.0 (NAPCORE, Recommendation 17 Jan 2025) [F] — [mobilityDCAT-AP](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/1.1.0/index.html):
  - Distribution mandatory: `mobilityDataStandard`, `format`, `rights`.
  - Optional: `communicationMethod` ("if the data interface … functions in a push or pull mode", controlled vocab `https://w3id.org/mobilitydcat-ap/communication-method`), `grammar`, `cnt:characterEncoding` and `adms:sample`. It **removes** checksum, byte size and temporal resolution from Distribution.
  - Frequency for data feeds "should correspond to the technical upload / data push frequency".
  - Validation is SHACL.
- StatDCAT-AP: current v1.0.1. A Working Group was active in April 2026, so a revision is under way [F README] — [StatDCAT-AP](https://raw.githubusercontent.com/SEMICeu/StatDCAT-AP/master/README.md).
- GeoDCAT-AP 3.0.0 is listed [F ecosystem section]. It was not read beyond that.
- Validation: SHACL via pySHACL 0.40.2 [F PyPI]. The EC ITB SHACL validator for DCAT-AP is [S], not visited.
- The Rolling Plan 2026 asks SDOs to "optimize the management of DCAT and DCAT-AP … in line with the standardisation request on a European Trusted Data Framework". It also asks them to "evaluate the suitability of DCAT for sharing of closed data, for example in a data spaces context" [F RP §3.1.3 B.1 Action 1].

| # | Class | What | Spec section | Label |
|---|---|---|---|---|
| 2 | — (no change vs DCAT 3) | Checksum {algorithm, lower-case hex} 0..1 per downloadURL. This is a provider catalogue field, not a consumer check policy. RDF only | [#Checksum](https://semiceu.github.io/DCAT-AP/releases/3.0.1/#Checksum) | F / I |
| 3 | C with standardised values (marginal) | mobilityDCAT-AP push/pull vocabulary, same idea as DSP transfer types | [mobilityDCAT-AP §4.11.3](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/1.1.0/index.html) | F |
| 4 | C with standardised values (marginal) | EU Frequency NAL as a value set for a coarse cadence label. No time of day, deadline or calendar | [#controlled-vocs](https://semiceu.github.io/DCAT-AP/releases/3.0.1/#controlled-vocs) | F / I |
| 8 | — | `has policy` points to ODRL, so concern 8 goes back to Q1 | [#Distribution.haspolicy](https://semiceu.github.io/DCAT-AP/releases/3.0.1/#Distribution.haspolicy) | F |
| 7, 9 | — (overlap) | `modified`/`issued` (DCAT, already assessed). Format, media type and character encoding overlap ODCS/Table Dialect | Distribution table | F / I |

### Inferences
- [I] No new spec text changes the earlier DCAT 3 verdict. DCAT-AP has no JSON Schema or JSON Schema-validated JSON form, so it stays penalised under the brief's ordering.
- [I] The Frequency NAL is comparable to the FpML code lists adopted in the verified run: a versioned, URI-identified code list the overlay can take values from.

### Gaps
- I did not read the EU Frequency NAL term list itself (op.europa.eu not fetched), so I cannot list its values.
- I did not open the DCAT-AP 3.0.2 draft or the GeoDCAT-AP 3.0.0 body.
- I did not visit the ITB validator.

## Q5. EU Rolling Plan for ICT Standardisation 2026: data chapters read first-hand

### Takeaway
RP 2026 (published March 2026) covers data in §3.0.1 "Data Economy" and §3.1.3 "Data interoperability". The latter carries the standards list. Many items are new relative to the earlier runs. Almost all are governance, terminology, RDF/semantic or IoT-context standards with no bearing on the 11 concerns. Leads worth one look by other tracks are OASIS OSLC Tracked Resource Set (concerns 2/6) and the OASIS Data Provenance Standards TC (concerns 7/11).

### Cited Findings
- Source: Rolling Plan 2026 PDF, §3.1.3 Data interoperability (printed pp. 98–117; C.1/C.2 at pp. 63–68 of the chapter numbering in the text). Text was extracted with pdftotext. The two-page layout interleaves columns, so attribution to sub-headings is approximate [F] — [RP 2026](https://interoperable-europe.ec.europa.eu/sites/default/files/custom-page/attachment/2026-03/cnect_rollingplan_ict_2026_spr_pr1.pdf).
- The 2026 chapter HTML pages returned HTTP 429 (rate limit), so I used the PDF.
- RP 2026 §3.0.1 Data Economy, actions B.1 [F]:
  - SDOs to map standards (1.1) and cover "all the data lifecycle" (1.2);
  - work with DSSC on cross-domain data (3);
  - cross-sector data-space pilots (4);
  - an exchange with open source (5).
  
  No specific standard is named in these actions.

**Standards named in RP 2026 §3.1.3 that earlier runs did not examine** (named [F]; relevance [I]):

| Standard (as named in RP) | One-line relevance to the 11 concerns [I] |
|---|---|
| CEN-CLC/JTC 25 EN 18235-1/-2/-3; CWA 18125, CWA 18245 | Requirements for trusted data transactions; no format (Q3). None |
| ETSI EN 303 760 (Semantic Interoperability guidelines), EN 304 199 (Data Catalogue Framework guidelines), TR 104 409/104 410 (Data Act Art. 33 analysis) | Guidelines; catalogue framework may profile DCAT-AP. Watch for 4/9 |
| CEN/TS 18170 (electronic archiving services), CEN/TC 468 | Archiving policy; marginal to retention in 8 |
| ETSI NGSI-LD API GS CIM 009 v1.9.1, Information Model GS CIM 006 v1.3.1, GS CIM 019 (encryption), GR CIM 048 (DCAT with NGSI-LD); ISG CIM moving to TC DATA | An interface spec only if a provider exposes NGSI-LD (see Q6). Otherwise none |
| ETSI SAREF ontologies; oneM2M Base Ontology (TS-0012 / ETSI TS 118 112) | IoT domain semantics; none |
| ISO/IEC 20546, TR 20547-2/-5, 20547-1/-3, 24688 (big data) | Vocabulary and architecture; none |
| ISO/IEC 38505-1/-2/-3 (governance of data; -3 data classification) | Classification guidance; labels for 8 only (Q6) |
| ISO/IEC 5207, 5212 (data usage terminology and guidance) | Terminology for "data usage"; maybe 8 wording; paywalled |
| ISO/IEC 9075 (SQL), 39075 (GQL) | SQL interface dialect (our SQL query interface); already implied by ODCS `servers` type. None new |
| ISO/IEC 11179 (metadata registries), 19583 (metadata concepts), 19763 (MFI), 15944 (business operational view) | Metadata registry semantics; overlap ODCS |
| ISO/IEC 25024:2015 (measurement of data quality), CD 25040.2 | Quality measures; possible referenced semantics for 10 indicators (lead) |
| ISO/IEC TS 27560:2023 (consent record information structure) | Consent records; none for consumer contracts |
| ISO 15836 (Dublin Core) | Already covered via DCMI |
| GS1 Digital Link, Web Vocabulary, EPCIS & CBV 2.0, GS1 EDI, GS1 Data Quality Framework | Supply-chain event data; EPCIS event time vs record time is a lead for 7 in GS1 feeds only |
| IEEE P3800 (Data Trading System), IEEE 7002, 7005, P7004, P7015, 1752, 3652.1 | Governance and privacy; none |
| IETF SDF (asdf WG) | IoT thing models; none |
| OASIS OData (ISO/IEC 20802-1/-2:2016) | HTTP query protocol; an interface spec where a provider is OData (assessed by other tracks; OData appears in earlier notes) |
| OASIS NIEM v6, genericode v1.0, ebXML RegRep (ISO 15000-3:2023) | Code lists (genericode, already in earlier notes) and registries; none new |
| OASIS Data Provenance Standards TC (2025; Data & Trust Alliance donation) | Provenance/lineage metadata; lead for 7 and 11 |
| OASIS OSLC Tracked Resource Set v3.0, OSLC Configuration Management v1.0 (listed in an OASIS block in the RP; exact chapter uncertain because of layout) | TRS "track additions to and removals from a set of resources": lead for 2 (provider file catalogue) and 6 |
| OGC (datacubes, WCPS) | Geospatial interfaces; none |
| W3C SKOS, PROV-N, RDF 1.2, SPARQL 1.2, JSON-LD 1.1, SHACL, OWL-Time, SDW BP | Semantic web stack; OWL-Time could give referenced semantics for intervals (1/4) but is RDF only |
| ITU-T Y.3600, Y.3659, Y.3660, Y.4505, Y.4812, SG11 data-management interfaces | None |
| ISO/IEC DIS 20151 (Dataspace concepts), AWI TR 25850, PWI 26189 (SC 38) | Concepts; none |
| SEMIC Core Vocabularies, ADMS / ADMS-AP, CPSV-AP, DCAT-AP family | Q4/Q6; none beyond value sets |

- RP 2026 also names ISO 8000 / ISO 8000-110 (industry chapter) and ISO/IEC 25012:2008 (AI chapter) [F RP]. Quality-model semantics could serve concern 10 only as referenced dimension names [I].
- Archived RP 2021 page "Big data, open data and PSI", later sections [F] — [archived page](https://interoperable-europe.ec.europa.eu/collection/rolling-plan-ict-standardisation/big-data-open-data-and-public-sector-information):
  - **OASIS:** OData (ISO/IEC 20802-1/-2:2016) and ebXML RegRep;
  - **OGC:** datacube schemas and WCPS;
  - **W3C:** DCAT, DXWG, "Work on licence in ODRL", and DWBP's DQV and **DUV** (`vocab-duv`);
  - CEN/WS ISAEN "Unique Identifier for Personal Data Usage Control in Big Data" (a CWA);
  - NGSI-LD (GS CIM 004/009); ISO/IEC 20546/20547; 38505-1/2/3;
  - ITU-T Y.3600, Y.4114, Y.4461 and X.1147/1603/1750/1751/1376;
  - Core Vocabularies, CPSV-AP, ADMS, GeoDCAT-AP and StatDCAT-AP.

### Inferences
- [I] The Rolling Plan is a landscape of EU policy-aligned data standards. Nothing in it targets consumer-side interface contracts. Its standards either describe datasets for publication (DCAT-AP), govern organisations (38505, EN 18235), or are domain/IoT APIs.
- [I] The two OASIS leads (OSLC TRS, DPS) are outside this track's candidates. They should go to whichever track covers integrity/identity (2, 6) and evidence (11).

### Gaps
- PDF layout interleaving means a few items may belong to a neighbouring chapter (noted above).
- The 2026 HTML chapter pages were rate-limited (429).
- I did not read OSLC TRS v3.0 or the OASIS DPS drafts.

## Q6. Brief candidates: SEMIC Core Vocabularies, ADMS, NGSI-LD, DUV, ISO/IEC 38505, Gaia-X/IDSA, SIMPL, DSSC

### Takeaway
None improves the set. Each is either RDF-only and catalogue- or registry-oriented, a domain API, governance guidance, or an architecture.

### Cited Findings
- **SEMIC Core Vocabularies:** RP describes them as "a default starting point for designing the conceptual and logical data models" and a basis for exchange models [F RP 2026 C.2 / RP 2021]. They are business-entity vocabularies (person, location, public organisation) and do not address interface behaviour [I]. Rejected.
- **ADMS:** "helping publishers of semantic assets to document … their name, their status, theme, version" [F RP]. It could describe a contract *as an asset* in a catalogue, but overlaps ODCS `id`/`version`/`status` and is RDF [I]. Rejected.
- **ETSI NGSI-LD:** API GS CIM 009 v1.9.1 and information model GS CIM 006 v1.3.1. It provides "attesting the provenance of information" and fine-grained encryption (GS CIM 019). ISG CIM work is moving to TC DATA [F RP 2026]. Python: `ngsildclient` 0.5.2, last released 2022-12-01 [F PyPI]. NGSI-LD is a provider API. Where a provider exposes it, its temporal properties (observedAt, createdAt/modifiedAt) would be the interface's native publication-time metadata for concern 7, the same role as OpenAPI headers [S from general knowledge of the spec, not read]. Not a contract standard. Rejected as a set member; note per interface.
- **W3C DUV:** "Dataset Usage Vocabulary", W3C Working Group **Note** of 15 Dec 2016, not a Recommendation. Classes include `duv:Usage`, `duv:UsageTool`, `duv:UserFeedback` and `duv:RatingFeedback` [F] — [DUV](https://www.w3.org/TR/vocab-duv/). It records consumer feedback and usage, so at most a weak overlap with 11, which OORS already owns [I]. Rejected.
- **ISO/IEC 38505-1/-2/-3:** governance of data; -3 is "Guidelines for Data Classification" [F RP]. Paywalled and not read. Guidance only; no machine format [I]. Rejected.
- **Gaia-X / IDSA information model:** not read first-hand. RP 2026 names IDSA as a data-space standards promoter and links its standards mapping [F RP]. DSP is the IDSA protocol's Eclipse successor (Q2) [F README]. Rejected, subsumed by DSP + ODRL + DCAT [I].
- **SIMPL:** mentioned many times in RP 2026 [F count]. Not read; it is EU data-space middleware, not a contract specification [S/I]. Rejected pending evidence.
- **DSSC Blueprint:** RP 2026 cites the "DSSC Data Spaces Blueprint and the Data Spaces Maturity Model" as pre-standardisation input to the maturity-model TS [F RP]. The dssc.eu Blueprint v2.0 URL now shows "Redirecting to the DSSC Archive" [F, fetched]. Architecture guidance [I]. Rejected.

### Inferences
- [I] This group adds no concern coverage and no JSON Schema-validated artefact.

### Gaps
- I read no first-hand text for NGSI-LD, Gaia-X, SIMPL, DSSC or ISO/IEC 38505 (time budget, paywalls).
- The NGSI-LD OpenAPI/JSON Schema artefacts on ETSI Forge were not checked.

## Q7. Candidates worth adding / rejected and why

### Takeaway
One optional, scoped addition: **ODRL 2.2 action and constraint terms for concern 8**, used either as values in the overlay or as a separate ODRL policy file validated by the **DSP 2025-1 Offer JSON Schema**. Two marginal value sets: the EU Frequency NAL (concern 4) and push/pull (concern 3, DSP or mobilityDCAT-AP). Everything else is rejected. The core set from the verified report is unchanged.

### Cited Findings
- **Worth adding (optional):**
  1. **ODRL 2.2 Common Vocabulary as referenced semantics for concern 8.** Use `odrl:anonymize` / `odrl:delete` as duty actions, plus `odrl:elapsedTime` (xsd:duration) for retention — [vocab §4.4.4](https://www.w3.org/TR/odrl-vocab/#x4-4-4-anonymize), [§4.4.11](https://www.w3.org/TR/odrl-vocab/#x4-4-11-delete), [§4.5.9](https://www.w3.org/TR/odrl-vocab/#x4-5-9-elapsed-time) [F]. This moves 8 (action) from C to **SE (partial)**.
     - *Option A (lightest):* overlay key whose value is an ODRL action IRI. This is "custom with standardised values", like the FpML pattern [I].
     - *Option B:* a separate `*.odrl.json` validated against DSP `contract-schema.json#/definitions/Offer` [F run], referenced from ODCS at root level.
     - Caveats for B [F run]: wrap as `permission: use` (DSP rejects obligation-only and `Set`); nested duties are unvalidated; validate against the definition, not the root (`oneOf` ambiguity); actions and left operands are free strings and need an org enum.
- **Marginal value sets (no new document type):**
  2. EU Vocabularies Frequency NAL for the cadence label (4) — [DCAT-AP #controlled-vocs](https://semiceu.github.io/DCAT-AP/releases/3.0.1/#controlled-vocs) [F].
  3. push/pull and finite/non-finite terms for who initiates transport (3) — [DSP transfer types](https://github.com/eclipse-dataspace-protocol-base/DataspaceProtocol/blob/main/specifications/transfer/transfer.process.protocol.md); [mobilityDCAT-AP communication method](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/1.1.0/index.html) [F].
- **Rejected:**
  - DSP protocol, catalogue, negotiation and `DataAddress`: needs a provider connector, overlaps ODCS `servers`, no timing/integrity/SLA fields [F/I].
  - ODRL temporal constraints for 1/3/4: rule-exercise semantics, no calendar or tolerance [F/I].
  - ODRL Data Spaces profile: immature CG draft [F].
  - Data Act Art. 33/36: obligations on providers and smart-contract vendors, no format [S-mirror].
  - EN 18235 / CWAs: requirements only, paywalled, Part 3 draft [S/F draft].
  - DCAT-AP family as documents: RDF + SHACL only, no JSON Schema; DCAT 3 verdict unchanged [F].
  - HVD / StatDCAT-AP / GeoDCAT-AP: no fields for 1–11 beyond DCAT [F/I].
  - SEMIC CV, ADMS, DUV, 38505, NGSI-LD, Gaia-X/IDSA IM, SIMPL, DSSC (Q6).
- **Watch items:**
  - ODRL 3.0 WG (charter draft; deliverables Q4 2027–2028; OWL + SHACL, so still no JSON Schema planned) [F charter].
  - ISO/IEC 26450 (DSP) publication [S].
  - prEN 18235-3 clause 8 "Data access" and Annex A [F draft contents / S].
  - CEN TS data catalogue implementation framework and ETSI EN 304 199 [F RP].

### Inferences
- [I] Under the brief's ordering, Option A is preferred. It adds no new document or validator and still ties the meaning to a W3C Recommendation. Option B is justified only if the contract must also carry usage restrictions (permitted purposes, prohibitions on onward sharing) or reuse provider-published ODRL offers verbatim (data-space providers under Art. 33).
- [I] Still custom after this track: field selection and redaction method (8), valid time (1), timing tolerance and calendar (3, 4), and everything listed as custom in the verified report. This track removes no custom concern entirely.

### Gaps
- I did not test the DSP Offer schema against provider-published offers from a real data space.
- I did not test whether datacli/ODCS tooling can carry an ODRL file via `authoritativeDefinitions` without lint errors.
