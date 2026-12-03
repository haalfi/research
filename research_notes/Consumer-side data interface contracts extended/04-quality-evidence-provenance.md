# Track 04: data-quality, service-level, provenance and execution-evidence standards

Scope: concerns 10 (per-rule indicator, objective, consequence; failure class), 11 (execution evidence), 2 (sizes, digests, deviations), 8 (redaction of received metadata), 1 (valid time / knowledge time of contract versions).
Access date for every source: 2026-12-03. Labels: [F] first-hand spec text, schema, code or preview pages read; [S] secondary or search extract; [I] inference.
Baseline for comparison: ODCS v3.2.0 quality/SLA (10), OORS v0.8 + Data Package v2 manifest (11).

Downloads and clones are in the scratchpad (`t4/`), not in the repo. Clones read: `spdx/spdx-3-model` tags 3.0.1 and 3.1-rc1, `CycloneDX/specification` (HEAD 2026-11-19), `OpenLineage/OpenLineage` (HEAD 2026-12-02), `open-telemetry/semantic-conventions` (HEAD 2026-12-02), `mlcommons/croissant` (HEAD 2026-11-16).

Unreachable sources:
- iso.org, including the OBP, returns 403 with `cf-mitigated: challenge` and `server: cloudflare`. This is the site, not the network.
- webstore.ansi.org preview PDFs also return 403.
- ecma-international.org: the tunnel closed mid-exchange.

Preview PDFs from vde-verlag.de and the standards.iteh.ai samples were reachable. They show only the front matter and the first clauses.

---

## Baseline: ODCS v3.2.0 quality slots relevant to this track

### Takeaway
ODCS `dimension` and library `metric` are closed enums. An ISO characteristic or measure id therefore cannot be put in them. It can only be attached by link through `quality[].authoritativeDefinitions`, or through `customProperties`.

### Cited Findings
- `DataQuality.dimension` is the enum `accuracy, completeness, conformity, consistency, coverage, timeliness, uniqueness` [F] — [ODCS v3.2.0 JSON Schema](https://raw.githubusercontent.com/bitol-io/open-data-contract-standard/main/schema/odcs-json-schema-v3.2.0.json)
- `DataQualityLibrary.metric` is the enum `nullValues, missingValues, invalidValues, duplicateValues, rowCount` [F] — [same schema](https://raw.githubusercontent.com/bitol-io/open-data-contract-standard/main/schema/odcs-json-schema-v3.2.0.json)
- `DataQuality` has `authoritativeDefinitions`, `businessImpact` ("Consequences of the rule failure.", examples `operational`, `regulatory`), `severity`, `unit`, `method`, `schedule`, `scheduler`, `tags` and `customProperties` [F] — [same schema](https://raw.githubusercontent.com/bitol-io/open-data-contract-standard/main/schema/odcs-json-schema-v3.2.0.json)

### Inferences
- The route for ISO terms is `authoritativeDefinitions: [{type: …, url: <ISO clause URL>}]` on a quality rule. This uses ISO as referenced semantics. It does not make ISO a validated value set [I].

### Gaps
- None for this baseline.

---

## Candidate 1: ISO 8000 series, ISO/IEC 25012, ISO/IEC 25024, ISO/IEC 5259-1..-5

### Profile
- **ISO/IEC 25012:2008.** First edition, 2008-12-15. JTC 1/SC 7, SQuaRE quality model division [F, preview]. Source: [25012 preview](https://www.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25012{ed1.0}en.pdf).
- **ISO/IEC 25024:2015.** First edition. JTC 1/SC 7 [F, preview]. Source: [iTeh sample](https://cdn.standards.iteh.ai/samples/35749/cab51b68a7bf4ae39ceade341bd4605a/ISO-IEC-25024-2015.pdf).
- **ISO 8000-8:2015.** First edition, 2015-11-15 [F, sample]. Source: [iTeh sample](https://cdn.standards.iteh.ai/samples/60805/be8fc414189e4e4b8383282034f68746/ISO-8000-8-2015.pdf). A search extract says ISO last reviewed and confirmed it in 2022 [S]. Source: [ISO page via search](https://www.iso.org/standard/60805.html).
- **ISO/IEC 5259-1:2024.** First edition, 2024-07. JTC 1/SC 42 [F, preview]. Source: [5259-1 preview](https://vde-verlag.de/iec-normen/preview-pdf/info_isoiec5259-1{ed1.0}en.pdf).
- **ISO/IEC 5259-2:2024.** First edition, 2024-11. JTC 1/SC 42 [F, preview]. Source: [5259-2 preview](https://vde-verlag.de/iec-normen/preview-pdf/info_isoiec5259-2{ed1.0}en.pdf).
- **All of them:** paywalled, ISO/IEC governance, 5-year systematic review cycle [I]. None has machine-readable artefacts: no schema, no code list, no URIs [I, none found].
- **Validator tooling:** none. These are requirement and measure documents, not formats [I].

### Cited Findings
- **25024 measures:**
  - 25024 defines quality measures (QMs) for 15 characteristics, clauses 8.2–8.16: accuracy, completeness, consistency, credibility, currentness, accessibility, compliance, confidentiality, efficiency, precision, traceability, understandability, availability, portability, recoverability [F, preview TOC]. Source: [25024 preview](https://www.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25024{ed1.0}en.pdf).
  - It has "Annex E (informative) QMs identifiers for characteristics and target entities" and "Annex D QMs in alphabetic order" [F, TOC]. Source: [iTeh sample](https://cdn.standards.iteh.ai/samples/35749/cab51b68a7bf4ae39ceade341bd4605a/ISO-IEC-25024-2015.pdf).
  - The introduction says the measures "are not intended to be exhaustive" and that users are "encouraged to refine them" [F]. Source: [same](https://cdn.standards.iteh.ai/samples/35749/cab51b68a7bf4ae39ceade341bd4605a/ISO-IEC-25024-2015.pdf).
- **5259-2 characteristics:**
  - 5259-2 lists 24 characteristics [F, preview TOC]. Source: [5259-2 preview](https://vde-verlag.de/iec-normen/preview-pdf/info_isoiec5259-2{ed1.0}en.pdf).
  - Inherent (§6.2): accuracy, completeness, consistency, credibility, currentness.
  - Inherent and system-dependent (§6.3): accessibility, compliance, efficiency, precision, traceability, understandability.
  - System-dependent (§6.4): availability, portability, recoverability.
  - Additional (§6.5): auditability, balance, diversity, effectiveness, identifiability, relevance, representativeness, similarity, timeliness.
  - Clause 8 covers "Data quality reporting" (8.2 "Data quality measure information"). Annex E compares the characteristics with 25012.
- **5259-2 lineage:** it "builds upon the ISO 8000 series, ISO/IEC 25012 and ISO/IEC 25024". Its normative references include ISO/IEC 25024 [F]. Source: [5259-2 preview](https://vde-verlag.de/iec-normen/preview-pdf/info_isoiec5259-2{ed1.0}en.pdf).
- **5259 series status:** when 5259-1 was published, -2 was at FDIS, -5 at DIS (2023) and TR 5259-6 at CD [F, footnotes]. Source: [5259-1 preview](https://vde-verlag.de/iec-normen/preview-pdf/info_isoiec5259-1{ed1.0}en.pdf). Part 1 is "Overview, terminology, and examples". Its §5.2.4 is "Data provenance" [F, TOC].
- **ISO 8000-8 §5 (categories):** quality is measured as syntactic quality (conformance to "requirements stated by the metadata"), semantic quality (correspondence to what the data represents) and pragmatic quality (suitability for a purpose). Syntactic and semantic quality are verified; pragmatic quality is validated [F]. Source: [ISO 8000-8 sample](https://cdn.standards.iteh.ai/samples/60805/be8fc414189e4e4b8383282034f68746/ISO-8000-8-2015.pdf).
- **ISO 8000-8 §5.1 and §5.2 (per-rule requirements):** for a measurement to conform, the following "shall be available" [F]. Source: [same](https://cdn.standards.iteh.ai/samples/60805/be8fc414189e4e4b8383282034f68746/ISO-8000-8-2015.pdf).
  - For each rule: "the definition of how compliance is to be measured" and "a description of what it means not to comply to a rule".
  - The rules not subject to checking, as a list.
  - "the definition of how deviations are registered and presented".
  - "the number of checks performed for each rule".
  - "the number of occurrences that comply with each rule".
- **ISO 8000-8 semantic criteria:** "mapped completely / consistently / meaningfully / unambiguously / correctly" [F]. Source: [same](https://cdn.standards.iteh.ai/samples/60805/be8fc414189e4e4b8383282034f68746/ISO-8000-8-2015.pdf).
- **Unreachable:** ISO 8000-61 (process), ISO 8000-110, ISO 8000-115, and ISO/IEC 5259-3/-4/-5. ISO and ANSI return 403 (Cloudflare challenge). No preview was found on vde-verlag/iTeh in this run.

### Comparison: ODCS `dimension` vs ISO/IEC 25012/25024 and 5259-2 [I unless noted]
| ODCS value | ISO 25012/25024 | ISO 5259-2 |
|---|---|---|
| accuracy | accuracy | accuracy |
| completeness | completeness | completeness |
| consistency | consistency | consistency |
| timeliness | currentness (closest) | timeliness (§6.5.9), currentness (§6.2.5) |
| conformity | compliance (closest); ISO 8000-8 "syntactic quality" | compliance |
| uniqueness | no characteristic; ISO 8000-8 "mapped unambiguously / consistently" | no characteristic |
| coverage | no characteristic; partly completeness | representativeness or diversity (partly) |
ISO characteristics with no ODCS value: credibility, precision, traceability, understandability, accessibility, confidentiality, efficiency, availability, portability, recoverability, plus 5259-2's additional ones.

### Per-concern coverage
| # | Class | Spec section | Label |
|---|---|---|---|
| 10 indicator | Custom, with standardised values (by reference): ISO characteristic or QM name cited via ODCS `authoritativeDefinitions`; not a validated value | 25024 §8.2–8.16 and Annex E; 5259-2 §6 ([preview](https://vde-verlag.de/iec-normen/preview-pdf/info_isoiec5259-2{ed1.0}en.pdf)) | F (TOC) / I |
| 10 objective, consequence | Custom, with referenceable semantics: ISO 8000-8 requires per rule "how compliance is measured" and "what it means not to comply"; no structure | ISO 8000-8 §5.1, §5.2 ([sample](https://cdn.standards.iteh.ai/samples/60805/be8fc414189e4e4b8383282034f68746/ISO-8000-8-2015.pdf)) | F |
| 10 failure class | None. ISO 8000-8 separates verification from validation (syntactic/semantic vs pragmatic), not fault side | ISO 8000-8 §5 | F / I |
| 11 | Custom, with referenceable semantics: ISO 8000-8 asks for checks performed, compliant occurrences, unchecked rules listed and deviation registration. OORS `measure.rowCount`/`failedRowCount` already hold the counts | ISO 8000-8 §5.1 | F / I |
| 2, 8, 1 | None found in the reachable text | — | I |

### Inferences
- ISO terms can be referenced by meaning but not used as validated ODCS values. The `dimension` enum is closed, and ISO publishes no URI per characteristic or measure [I].
- 5259-2 supersedes 25012 as the richer list for analytics. It adds timeliness, which matches ODCS [F TOC / I].
- ISO 8000-8 §5.1 is the strongest normative text found for the per-rule triple "measurement, non-compliance meaning, deviation registration". It gives the overlay's concern-10 fields a citable definition, but no schema [I].
- Not worth adding as a document type. Worth citing as the definition source for the overlay's per-rule fields and for an optional ISO-characteristic link on quality rules [I].

### Gaps
- The format of the 25024 measure identifiers (Annex E) was not seen. A search lead pointing to identifiers such as "Acc-I-1" was not confirmed.
- The 5259-2 measure list and reporting fields (§8.2) were not seen, so it is unknown whether 5259-2 §8.2 defines fields that map onto OORS results.
- ISO 8000-61, -110, -115 and ISO/IEC 5259-3/-4/-5 were unreachable.
- Whether ISO OBP clause URLs are stable enough to use as `authoritativeDefinitions.url` was not tested (OBP was unreachable).

---

## Candidate 2: SPDX 3.0.1, Dataset profile (with AI and Build)

### Profile
- **Version:** current release 3.0.1. The model repo tag commit is 2024-12-12 [F git].
- **3.1:** `3.1-rc1` is tagged in the model repo (2026-01-24) [F git]. `spdx.github.io/spdx-spec/v3.1/` redirects to `v3.1-dev` [F]. So 3.1 was not released at the cutoff [I].
- **Governance:** SPDX project at the Linux Foundation, Community Specification licence (`SPDX-License-Identifier: Community-Spec-1.0` in model files) [F].
- **Serialisation and validation:**
  - JSON-LD with a published JSON Schema, `$schema` 2020-12, at `https://spdx.org/schema/3.0.1/spdx-json-schema.json` (fetched; it has `dataset_*` defs) [F].
  - An RDF/SHACL model is also published [F, via the spdx-python-model README].
- **Python tooling:**
  - `spdx-tools` 0.8.5 (2026-03-13). It fully validates only v2.2/v2.3. v3 support is "experimental" and "v0.8 only supports **writing**, not **reading** SPDX 3.0 documents" [F]. Source: [PyPI](https://pypi.org/project/spdx-tools/).
  - `spdx-python-model` 0.0.6 (2026-06-23). Its bindings are "auto-generated from the RDF and SHACL" via shacl2code [F]. Source: [PyPI](https://pypi.org/project/spdx-python-model/).
- **Adoption:** not checked in this run (software SBOMs are widely used, but no data-pipeline use of the Dataset profile was found) [I].

### Cited Findings
- **DatasetPackage:** a subclass of `/Software/Package`. Properties [F]. Source: [DatasetPackage 3.0.1](https://spdx.github.io/spdx-spec/v3.0.1/model/Dataset/Classes/DatasetPackage/); [model file](https://raw.githubusercontent.com/spdx/spdx-3-model/3.0.1/model/Dataset/Classes/DatasetPackage.md).
  - Free text: `anonymizationMethodUsed`, `dataCollectionProcess`, `dataPreprocessing`, `datasetNoise`, `datasetUpdateMechanism`, `intendedUse`, `knownBias`.
  - `confidentialityLevel` (ConfidentialityLevelType).
  - `datasetAvailability` (DatasetAvailabilityType).
  - `datasetSize` (xsd:nonNegativeInteger).
  - `datasetType` (minCount 1).
  - `hasSensitivePersonalInformation` (PresenceType).
  - `sensor` (DictionaryEntry).
- **DatasetPackage restrictions in 3.0.1:** `builtTime`, `originatedBy`, `releaseTime` and `downloadLocation` each have minCount 1 [F]. 3.1-rc1 removes these restrictions and adds `/Core/inLanguage` [F, diff of tags].
- **Property semantics** [F]. Source: [model, Dataset/Properties](https://raw.githubusercontent.com/spdx/spdx-3-model/3.0.1/model/Dataset/Properties/datasetSize.md).
  - `datasetSize`: "The size is to be measured in bytes".
  - `anonymizationMethodUsed`: "A free-form text that describes the methods used to anonymize the dataset".
  - `datasetUpdateMechanism`: "A free-form text that describes a mechanism to update the dataset".
- **`ConfidentialityLevelType`:** the Traffic Light Protocol, values `red`, `amber`, `green`, `clear` [F]. Source: [model, Vocabularies](https://raw.githubusercontent.com/spdx/spdx-3-model/3.0.1/model/Dataset/Vocabularies/ConfidentialityLevelType.md).
- **Integrity:** every Element has `verifiedUsing` (IntegrityMethod/Hash). `HashAlgorithm` covers adler32, the blake2b family and others [F]. Source: [model Core](https://raw.githubusercontent.com/spdx/spdx-3-model/3.0.1/model/Core/Vocabularies/HashAlgorithm.md).
- **Build:** properties `buildType`, `buildId`, `configSourceEntrypoint`, `configSourceUri`, `configSourceDigest`, `parameter`, `buildStartTime`, `buildEndTime`, `environment` [F]. Source: [Build class](https://raw.githubusercontent.com/spdx/spdx-3-model/3.0.1/model/Build/Classes/Build.md).
  - Relationships: `hasInput` and `hasOutput` ("The `from` Build has each `to` Element as an input, during a LifecycleScopeType period").
  - A Relationship carries `completeness`, `startTime` and `endTime` [F].
- **Artifact time properties:** `builtTime`, `releaseTime`, `validUntilTime` ("until when the artifact can be used before its usage needs to be reassessed"). `CreationInfo.created` gives document creation time [F]. Source: [Core/Properties/validUntilTime](https://raw.githubusercontent.com/spdx/spdx-3-model/3.0.1/model/Core/Properties/validUntilTime.md).

### Per-concern coverage
| # | Class | Spec section | Label |
|---|---|---|---|
| 2 size, digest | Native, as a dataset declaration (`datasetSize`, `verifiedUsing` Hash), not a per-file delivery catalogue; deviation policy none | [DatasetPackage](https://spdx.github.io/spdx-spec/v3.0.1/model/Dataset/Classes/DatasetPackage/), Core `verifiedUsing` | F / I |
| 8 | Classification only: `confidentialityLevel` (TLP enum, native) and `hasSensitivePersonalInformation`. Redaction action: none; `anonymizationMethodUsed` is free text about the dataset, not received metadata | Dataset Properties | F / I |
| 11 | Native in SPDX's own document type: Build + `hasInput`/`hasOutput` + start/end times + `configSourceDigest`. Contract version: custom (model the contract as a File/Element and relate it; no contract field) | Build class, RelationshipType | F / I |
| 1 | Partial: `releaseTime` and `validUntilTime` give an end of validity; `CreationInfo.created` gives knowledge time of the document. No valid-from; not bitemporal | Core Artifact, CreationInfo | F / I |
| 10 | None | — | I |

### Inferences
- SPDX can hold a run record (Build, inputs with hashes, times). That record overlaps OORS + the Data Package manifest. It also brings a large graph model, Python read support that is still immature (spdx-tools cannot read v3), and SHACL-generated bindings [I].
- TLP `confidentialityLevel` is a reusable, referenceable value set for "how sensitive is this received metadata". The overlay could cite it for concern 8 classification, but not for the redaction action [I].
- Not worth adding [I].

### Gaps
- SPDX AI profile (`AIPackage`) fields were not read. The brief marks them as low relevance.
- Named adopters of the SPDX Dataset profile were not checked.

---

## Candidate 3: CycloneDX 1.7 (ECMA-424 2nd edition), `data` component

### Profile
- **Version:** 1.7, October 2025, "ECMA-424, 2nd Edition". 1.6 was April 2024, ECMA-424 1st Edition. "Transparency Exchange Language v2.0" is listed as "Coming in 2026" [F]. Source: maintainer `docgen/static/releases.json` in the [CycloneDX spec repo](https://raw.githubusercontent.com/CycloneDX/specification/master/docgen/static/releases.json).
- **Governance:** OWASP Foundation and Ecma TC54, royalty-free patent policy [F, README]. Source: [CycloneDX README](https://raw.githubusercontent.com/CycloneDX/specification/master/README.md). The Ecma page was unreachable.
- **Validation:** JSON Schema `bom-1.7.schema.json`, plus XSD and protobuf [F]. Source: [CycloneDX 1.7 JSON reference](https://cyclonedx.org/docs/1.7/json/).
- **Python:** `cyclonedx-python-lib` 11.14.0 (2026-11-30) and `cyclonedx-bom` 9.0.2 (2026-12-01) [F, PyPI]. Their validator features were not read in this run. Source: [PyPI](https://pypi.org/project/cyclonedx-python-lib/).
- **Cadence:** about yearly minor releases (1.6 in 2024-04, 1.7 in 2025-10) [F/I].

### Cited Findings
- **`component.type`** includes `data` and `machine-learning-model`. `component.data[]` (componentData) "SHOULD be specified for any component of type `data`" [F]. Source: [bom-1.7 schema](https://cyclonedx.org/docs/1.7/json/).
- **componentData** fields [F]:
  - `type` (`source-code|configuration|dataset|definition|other`), `name`.
  - `contents` {`attachment`, `url`, `properties`}.
  - `classification` (free string: "tags data according to its type, sensitivity, and value").
  - `sensitiveData` (array of free strings).
  - `description` ("Can describe size of dataset…").
  - `governance` {`custodians`, `stewards`, `owners`}.
- **`component.hashes`:** algorithm enum MD5…SHA3-512, BLAKE2b-256/384/512, BLAKE3, Streebog [F].
- **`formulation[].workflows[]` and `tasks[]`** [F]:
  - Fields: `trigger`, `steps`, `inputs`, `outputs`, `timeStart`, `timeEnd`, `resourceReferences`, `properties`.
  - `inputType` has `source`, `target`, `resource`, `parameters`, `environmentVars`, `data`.
  - `outputType.type` is the enum `artifact|attestation|log|evidence|metrics|other`.
- **`externalReference.type`** includes `quality-metrics`, `evidence`, `formulation`, `configuration`, `log`, `attestation`. There is no contract type [F].

### Per-concern coverage
| # | Class | Spec section | Label |
|---|---|---|---|
| 2 | Digest native (`component.hashes`); size none (free text in `description`, or `properties`); deviation none | [1.7 JSON: components.hashes, components.data](https://cyclonedx.org/docs/1.7/json/) | F |
| 8 | Custom-like: `classification` and `sensitiveData` are free strings; no redaction action | componentData | F / I |
| 11 | Native in CycloneDX's own document type: formulation workflow/task with inputs, outputs, times. Contract version: custom (`properties` or an externalReference of type `other`/`configuration`) | formulation, workflow, task, inputType | F / I |
| 10 | None (`externalReference` `quality-metrics` is only a link) | externalReference | F / I |
| 1 | None found | — | I |

### Inferences
- CycloneDX overlaps SPDX almost entirely for these concerns. It is weaker for concern 8 (no enum) and stronger in JSON Schema strictness and Python tooling maturity [I].
- For concern 11 it would duplicate OORS + manifest, and it lacks per-check results. Not worth adding unless the organisation already exchanges CycloneDX BOMs [I].

### Gaps
- Validation features of `cyclonedx-python-lib` and the ECMA-424 2nd edition page were not read (Ecma unreachable).

---

## Candidate 4: MLCommons Croissant 1.1 + RAI 1.0 (re-check only)

### Takeaway
Croissant 1.1 adds versioning guidance, sha256 checksums, live datasets, PROV-O provenance and DUO data-use terms. The earlier verdict ("ML-oriented, overlaps ODCS") stands. It is JSON-LD validated by `mlcroissant`, and no JSON Schema was found.

### Cited Findings
- "Version 1.1, Published: 2026-01-29" [F]. Source: [Croissant 1.1 spec](https://raw.githubusercontent.com/mlcommons/croissant/main/docs/croissant-spec-1.1.md).
- **Versioning:** semver is recommended. PATCH means "the data remains the same"; MINOR adds data; MAJOR changes existing data [F]. Section "Dataset Versioning/Checkpoints". Source: [same](https://raw.githubusercontent.com/mlcommons/croissant/main/docs/croissant-spec-1.1.md).
- **Checksums:** "Each one of the `FileObject`s … may provide a checksum using the sha256 property". `contentSize` is listed among the FileObject properties [F]. Source: [same](https://raw.githubusercontent.com/mlcommons/croissant/main/docs/croissant-spec-1.1.md).
- **Live datasets:** `isLiveDataset: true`. Croissant "recommends not to specify checksum on files which are expected to be updated" [F]. This is the nearest standard text found for a digest deviation policy. Source: [same](https://raw.githubusercontent.com/mlcommons/croissant/main/docs/croissant-spec-1.1.md).
- **Provenance:** "Croissant recommends using the W3C PROV Ontology (PROV-O)", with `prov:wasDerivedFrom`, `prov:wasGeneratedBy` and `prov:wasAttributedTo` on the dataset or a FileObject [F]. Section "Provenance Representation". Source: [same](https://raw.githubusercontent.com/mlcommons/croissant/main/docs/croissant-spec-1.1.md).
- **Data-use conditions:** expressed with DUO via `sc:usageInfo` and `sc:DefinedTerm` [F]. Source: [same](https://raw.githubusercontent.com/mlcommons/croissant/main/docs/croissant-spec-1.1.md).
- **RAI spec is "Version 1.0".** `rai:personalSensitiveInformation` is free text. A spec example describes the redacted elements in prose [F]. Source: [RAI spec](https://raw.githubusercontent.com/mlcommons/croissant/main/docs/croissant-rai-spec.md).
- **Validation:** `mlcroissant` 1.1.1 (2026-10-05) provides `mlcroissant validate --jsonld …` [F]. Source: [PyPI](https://pypi.org/project/mlcroissant/). No `*schema*.json` file is in the repo [F, find].

### Per-concern coverage
| # | Class | Spec section | Label |
|---|---|---|---|
| 2 | Native (sha256, contentSize per FileObject), plus a live-dataset checksum rule; deviation policy only as prose guidance | "Checksums", "Live Datasets" ([1.1](https://raw.githubusercontent.com/mlcommons/croissant/main/docs/croissant-spec-1.1.md)) | F |
| 8 | Free text (`rai:personalSensitiveInformation`) | [RAI](https://raw.githubusercontent.com/mlcommons/croissant/main/docs/croissant-rai-spec.md) | F |
| 11 | Referenced (PROV-O terms in JSON-LD); no run or check record | "Provenance Representation" | F / I |
| 1, 10 | None | — | I |

### Inferences
- Verdict unchanged: Croissant overlaps the Data Package manifest for concern 2 and adds no JSON Schema [I].
- The live-dataset checksum guidance is worth citing in the overlay's deviation policy text (concern 2) as referenced semantics [I].

### Gaps
- None material for this re-check.

---

## Candidate 5: W3C PROV-JSON and PROV-JSONLD (serialisation question only)

### Takeaway
PROV now has a JSON-Schema-validated JSON serialisation: PROV-JSONLD, a W3C Member Submission of 2024-08-25 with `schema.json` (draft-07). This removes the "SHACL/RDF-only" objection to PROV-O. It does not add contract-version or failure-class semantics.

### Cited Findings
- PROV-JSON is a "W3C Member Submission 24 April 2013" (Southampton). "A schema for PROV-JSON is provided … written using … [JSON-SCHEMA] (Version 4)" [F]. Source: [PROV-JSON](https://www.w3.org/submissions/prov-json/).
- PROV-JSONLD is a "W3C Member Submission 25 August 2024", editors Moreau and Huynh (King's College London) [F]. Source: [PROV-JSONLD](https://www.w3.org/submissions/prov-jsonld/).
  - It publishes "The JSON Schema for PROV-JSONLD schema.json", a JSON-LD context and `provext.ttl`.
  - Its embedded schema declares `"$schema": "http://json-schema.org/draft-07/schema#"`.
  - Feedback goes to GitHub `openprov/prov-jsonld`.
- A Member Submission carries "no endorsement of its content by W3C" [F]. Source: [PROV-JSONLD status](https://www.w3.org/submissions/prov-jsonld/).
- Python `prov` 3.3.1 was released 2026-11-24 [F, PyPI]. Source: [PyPI prov](https://pypi.org/project/prov/).

### Per-concern coverage
| # | Class | Spec section | Label |
|---|---|---|---|
| 11 | Native for "activity used entity at time t" (`prov:Usage`, §4.9), JSON-Schema validated; contract version only as an Entity the activity used (custom identifier convention) | [PROV-JSONLD §4](https://www.w3.org/submissions/prov-jsonld/) | F / I |
| 10, 2, 8, 1 | None (no checks, digests or redaction; validity only via generic attributes) | — | I |

### Inferences
- PROV-JSONLD is the PROV-O option the earlier ordering would allow. It still overlaps OORS + manifest, and it has the weakest governance (a Member Submission, not a Recommendation). Not worth adding; PROV terms stay referenced semantics [I].

### Gaps
- Whether Python `prov` reads or writes PROV-JSONLD (as opposed to PROV-JSON) was not checked.

---

## Candidate 6: OpenTelemetry semantic conventions and Logs data model (brief)

### Takeaway
No data-quality or data-pipeline semconv exists. One new referenceable split for concern 10: CI/CD `cicd.pipeline.result` distinguishes `failure` ("compile error or a failing test") from `error` ("an error in the CI/CD system"). That is the subject failing vs the executing system failing. It is release-candidate stability.

### Cited Findings
- Semconv latest release is v1.45.0 (repo HEAD 2026-12-02) [F]. Source: [CHANGELOG](https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/CHANGELOG.md).
- **`error.type`** is Stable [F]. Source: [error registry](https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/model/error/registry.yaml).
  - It "SHOULD be predictable, and SHOULD have low cardinality".
  - "If the operation has completed successfully, instrumentations SHOULD NOT set `error.type`".
  - Domains with their own codes should use a domain attribute and also set `error.type`.
- **Recording errors:** a 404 "is not an error when the application is simply checking whether the resource exists". "Errors that were retried or handled … SHOULD NOT be recorded" [F]. Source: [recording-errors.md](https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/docs/general/recording-errors.md).
- **Database spans** are Stable. "Semantic conventions for individual systems SHOULD specify which values of `db.response.status_code` classify as errors" [F]. Source: [database-spans.md](https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/docs/db/database-spans.md). Messaging spans are "Development" [F]. Source: [messaging-spans.md](https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/docs/messaging/messaging-spans.md).
- **`cicd.pipeline.result`** (release_candidate): `success`, `failure`, `error`, `timeout`, `cancellation` [F]. Source: [cicd registry](https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/model/cicd/registry.yaml).
  - `failure` = "did not finish successfully, eg. due to a compile error or a failing test".
  - `error` = "failed due to an error in the CI/CD system, eg. due to the worker being killed".
- **`test.suite.run.status`** (development): `success`, `failure`, `skipped`, `aborted`, `timed_out`, `in_progress`. **`test.case.result.status`**: `pass`, `fail` [F]. Source: [test registry](https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/model/test/registry.yaml).
- **Logs data model** is Stable. Its record fields include `Timestamp`, `ObservedTimestamp`, `Body`, `Resource`, `InstrumentationScope`, `Attributes` and `EventName` ("identifies the class / type of event") [F]. Source: [logs data-model.md](https://raw.githubusercontent.com/open-telemetry/opentelemetry-specification/main/specification/logs/data-model.md).
- No data-quality semconv proposal was found by search (lead only; the issue tracker was not browsed) [S]. Source: [search result: how-to-write conventions](https://opentelemetry.io/docs/specs/semconv/how-to-write-conventions/).

### Per-concern coverage
| # | Class | Spec section | Label |
|---|---|---|---|
| 10 failure class | Custom, with partial referenceable semantics: adds `cicd.pipeline.result` failure vs error (subject vs executor) to RFC 9110 and the OTel span rules; no provider-fault value | [cicd registry](https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/model/cicd/registry.yaml) | F / I |
| 11 | Logs data model as an envelope (EventName + Attributes) is possible, but with no data-read semantics → custom | [logs data model](https://raw.githubusercontent.com/open-telemetry/opentelemetry-specification/main/specification/logs/data-model.md) | F / I |
| 2, 8, 1 | None | — | I |

### Inferences
- The verdict on concern 10 is unchanged: custom with partial referenceable semantics. `cicd.pipeline.result` gives an "our system failed" definition. It is usable as overlay value documentation, not as a value set to adopt [I].

### Gaps
- The semantic-conventions issue tracker was not browsed for an open data-quality proposal.

---

## Candidate 7: OpenLineage facets since spec 2-0-2

### Takeaway
Core spec is still 2-0-2. New since the earlier verdict:
- a `test` run facet (TestRunFacet 1-0-2);
- DataQualityAssertions 1-2-0 with `severity` (= configured consequence: `error` blocks, `warn` does not), `expected`/`actual`, and `status` `pass|fail|error|skip`;
- input statistics (rows, bytes, files).

No facet references a contract or classifies fault.

### Cited Findings
- Core `$id` is `https://openlineage.io/spec/2-0-2/OpenLineage.json` [F]. Source: [OpenLineage.json](https://raw.githubusercontent.com/OpenLineage/OpenLineage/main/spec/OpenLineage.json).
- **DataQualityAssertionsDatasetFacet 1-2-0**, per assertion [F]. Source: [facet 1-2-0](https://openlineage.io/spec/facets/1-2-0/DataQualityAssertionsDatasetFacet.json).
  - Fields: `assertion` (required, "Classification of the test, e.g. 'not_null'…"), `success` (required), `column`, `severity`, `name`, `description`, `expected`, `actual`, `content`, `contentType`, `params`, `status`.
  - `severity`: "The configured consequence of a test failure: 'error' (blocks pipeline execution) or 'warn'".
  - `status`: "'pass' …, 'fail' (issues found), 'error' (unknown: the test could not be evaluated, e.g. its query failed), 'skip' (unknown: the test was not executed)".
  - Both are plain strings in the schema; the values are documented, not enum-validated.
- **TestRunFacet 1-0-2** [F]. Source: [TestRunFacet](https://raw.githubusercontent.com/OpenLineage/OpenLineage/main/spec/facets/TestRunFacet.json).
  - Fields: `tests[]` {`name`, `status` (required), `severity`, `type`, `description`, `expected`, `actual`, `content`, `contentType`, `params`}.
  - Described as "capturing test outcomes and configured severities independently of dataset attribution".
- **CHANGELOG** [F]. Source: [CHANGELOG](https://raw.githubusercontent.com/OpenLineage/OpenLineage/main/CHANGELOG.md).
  - `severity` was added in 1.43.0 and `expected`/`actual` in 1.47.0.
  - TestRunFacet was added in 1.46.0, and dbt emits it.
  - `status` on assertions (facet 1-2-0) is under "Unreleased" after 1.55.0.
- **InputStatisticsInputDatasetFacet** {`rowCount`, `size` ("size in bytes read"), `fileCount`} [F]. **DatasetVersionDatasetFacet** {`datasetVersion`}. **ExecutionParametersRunFacet** {`parameters[]` {`key`, `name`, `description`, `value`}} [F]. Source: [spec/facets](https://raw.githubusercontent.com/OpenLineage/OpenLineage/main/spec/facets/InputStatisticsInputDatasetFacet.json).
- A case-insensitive grep for "contract" over `spec/` returns no hits [F].
- `openlineage-python` 1.55.0 was released 2026-10-29 [F, PyPI]. Source: [PyPI](https://pypi.org/project/openlineage-python/).

### Per-concern coverage
| # | Class | Spec section | Label |
|---|---|---|---|
| 10 consequence | Native but narrow: `severity` defined as consequence (`error` blocks / `warn`); objective as `expected` string | [DataQualityAssertions 1-2-0](https://openlineage.io/spec/facets/1-2-0/DataQualityAssertionsDatasetFacet.json) | F |
| 10 failure class | None: `status` error/skip = "unknown", same as OORS; no fault side | same | F / I |
| 11 | Native for what was read (input datasets, rowCount, bytes, fileCount, datasetVersion) and checks run. Contract version: custom (ExecutionParametersRunFacet key/value, or a custom facet) | InputStatistics, DatasetVersion, ExecutionParameters, TestRun facets | F / I |
| 2 | Observed bytes and rows native; digests none | InputStatistics | F |
| 8, 1 | None | — | I |

### Inferences
- OpenLineage is now close to OORS for per-check results, and it is richer for what was read. A consumer that already emits OpenLineage could carry concern 11 in OL plus one custom facet `contractRef {contractId, version}` [I].
- OORS remains the only standard that references ODCS ids and versions natively. Keep OORS. Treat OL as an optional parallel emitter, not a replacement [I].
- The 1-2-0 `status` is unreleased at the cutoff: the published 1.55.0 client has facet 1-1-0 [F/I].

### Gaps
- Whether the facet URL `openlineage.io/spec/facets/1-2-0/…` (it resolves, HTTP 200) is final or a pre-release publish is unclear.

---

## Candidate 8: Valid time and knowledge time standards (concern 1)

### Takeaway
No JSON-Schema-validated standard states both a contract version's valid period and its knowledge (transaction) time.
- Semantics are referenceable:
  - schema.org `validFrom`/`validThrough`;
  - DCMI `dct:valid`;
  - OWL-Time intervals.
- JSON Schema 2020-12 has `date-time` and `duration` formats, but no interval format.

### Cited Findings
- OWL-Time is a "W3C Candidate Recommendation Draft 15 November 2022". It defines `:TemporalEntity` with `:hasBeginning`/`:hasEnd`, and `:ProperInterval` → `:DateTimeInterval` [F]. RDF/OWL only; the page does not mention JSON [F]. Source: [OWL-Time](https://www.w3.org/TR/owl-time/).
- schema.org `validFrom` is "The date when the item becomes valid". Range Date/DateTime. Used on Certification, Demand, FinancialIncentive, LocationFeatureSpecification, MonetaryAmount, Offer, OpeningHoursSpecification, Permit, PriceSpecification (not Dataset or CreativeWork) [F]. Source: [schema.org validFrom](https://schema.org/validFrom).
- schema.org `validThrough` is "The date after when the item is not valid" (equivalent `cmns-dt:hasEndDate`) [F]. Source: [schema.org validThrough](https://schema.org/validThrough).
- DCMI `dct:valid` is "Date (often a range) of validity of a resource". The recommended practice is to describe "the date, date/time, or period of time as recommended for the property Date" [F]. Source: [DCMI valid](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/valid/).
- JSON Schema 2020-12 §7.3.1: "Date and time format names are derived from RFC 3339 … The duration format is from the ISO 8601 ABNF as given in Appendix A of RFC 3339". The listed formats are date-time, date, time and duration [F]. Source: [JSON Schema validation 2020-12](https://json-schema.org/draft/2020-12/json-schema-validation).
- SPDX `releaseTime`/`validUntilTime` and `CreationInfo.created` (see Candidate 2) give end-of-validity and creation time, not a bitemporal pair [F/I].
- ISO 8601-1/-2 interval text was unreachable (ISO 403).

### Per-concern coverage
| # | Class | Spec section | Label |
|---|---|---|---|
| 1 valid time | Custom, with referenceable semantics: two `date-time` fields named and defined after schema.org `validFrom`/`validThrough` (or `dct:valid`), each validated by JSON Schema `format: date-time` | [schema.org validFrom](https://schema.org/validFrom), [JSON Schema §7.3.1](https://json-schema.org/draft/2020-12/json-schema-validation) | F / I |
| 1 knowledge time | Custom (git commit time, or an overlay `recordedAt`); no standard field found for transaction time of a document version | — | I |

### Inferences
- The earlier overlay choice (`dct:valid` semantics) stands. Add schema.org `validFrom`/`validThrough` as the split-field naming precedent [I].
- `validThrough` is defined as "after when the item is not valid". It is ambiguous between an inclusive and an exclusive end. The overlay should state half-open intervals itself [I].

### Gaps
- SQL:2011 application-time vs system-time periods were not fetched here (another track covers SQL).
- ISO 8601-2 open or unknown interval ends were not read (paywalled, ISO unreachable).

---

## Candidate 9: Open, vendor-neutral data-quality rule specs (brief)

### Takeaway
No open, governed, vendor-neutral DQ rule specification was found besides ODCS's own `quality` block (5 library metrics). The other hits are product-tied or proposal-stage.

### Cited Findings
- DataHub publishes an "open assertions spec": YAML checks compiled into tool artefacts. It is product documentation [S, search lead]. Source: [DataHub open assertions spec](https://docs.datahub.com/docs/assertions/open-assertions-spec).
- "Open DataQoS as Code" is described as a vendor-neutral YAML proposal with no CLI yet [S, search lead]. Source: [Medium article](https://medium.com/exploring-the-frontier-of-data-products/data-quality-of-service-dataqos-as-code-reusable-component-444e7d5fade1).
- Google CloudDQ and Alibaba DataWorks DQ specs are vendor-bound [S]. Source: [Alibaba guide](https://www.alibabacloud.com/help/en/dataworks/developer-reference/data-quality-spec-configuration-guide).
- ODCS library metrics: `nullValues`, `missingValues`, `invalidValues`, `duplicateValues`, `rowCount` [F]. Source: [ODCS schema](https://raw.githubusercontent.com/bitol-io/open-data-contract-standard/main/schema/odcs-json-schema-v3.2.0.json).

### Inferences
- Nothing here qualifies under the brief's "proven" test. ODCS stays the rule host [I].

### Gaps
- No published DAMA dimension specification was looked up. DAMA DMBOK is a book, not a spec [I].

---

## Candidates worth adding / rejected and why

### Takeaway
No new document type should join the set for concerns 10, 11, 2, 8 or 1. Three items are worth adding as referenced semantics in the org overlay:
1. ISO 8000-8 §5.1/§5.2 per-rule requirements, plus an optional ISO/IEC 25012/5259-2 characteristic link on ODCS quality rules;
2. the OpenLineage `severity`/`status` definitions and OTel `cicd.pipeline.result` failure/error as cited definitions for the concern-10 fields;
3. the TLP `confidentialityLevel` value set (via SPDX) for concern-8 classification.

### Cited Findings
- See the candidate sections above. Every claim there carries its source.

### Inferences
- **Add as referenced semantics (no new document) [I]:**
  - ISO 8000-8 §5.1/§5.2: definition source for the overlay per-rule fields. Fields: measurement definition, non-compliance meaning, deviation registration, rules not checked. Also for evidence counts (checks performed, compliant occurrences).
  - ISO/IEC 25012/25024/5259-2 characteristic names: optional `authoritativeDefinitions` link on ODCS quality rules. The ODCS `dimension` enum is closed, so ISO values cannot replace it.
  - OpenLineage DataQualityAssertions 1-2-0 `severity` definition ("configured consequence … blocks / warn"): definition for the concern-10 "consequence".
  - OTel `cicd.pipeline.result` `failure` vs `error`: definition of the "our-side" class in the failure-class enum, next to RFC 9110 and OTel span rules.
  - TLP values (`red|amber|green|clear`, as used by SPDX `confidentialityLevel`): optional classification of received metadata (concern 8). The redaction action stays custom.
  - schema.org `validFrom`/`validThrough`: naming precedent for the overlay valid period (concern 1).
  - Croissant `isLiveDataset` checksum guidance: prose precedent for the concern-2 deviation policy.
- **Optional, scoped [I]:** OpenLineage as a parallel evidence emitter, where pipelines already emit OL. It carries input statistics and check results, plus a custom `contractRef` facet. OORS stays the contract-linked evidence record.
- **Rejected [I]:**
  - SPDX 3.0.1 Dataset/Build: overlaps OORS + manifest. Python v3 tooling cannot read documents. Concern-8 fields are classification or free text.
  - CycloneDX 1.7: same overlap. `classification`/`sensitiveData` are free text. No size field and no per-check results.
  - Croissant 1.1: unchanged verdict. ML-oriented, JSON-LD without JSON Schema, overlaps the manifest.
  - PROV-JSONLD: now JSON-Schema validated, but a Member Submission, overlaps OORS, and has no contract or check semantics.
  - OWL-Time: RDF only, CRD status.
  - OTel Logs as evidence record: no data-read semantics.
  - ISO 8000/25012/25024/5259 as formats: none exist; paywalled text and no URIs.
- **Matrix effect:**
  - Concern 10 stays custom (failure class) with partial referenceable semantics. The semantics base is now wider: ISO 8000-8, OL severity/status, OTel cicd result.
  - Concern 11 is unchanged (OORS + manifest).
  - Concern 2: digest/size unchanged; deviation policy still none (Croissant guidance is prose).
  - Concern 8: action stays custom; classification can cite TLP.
  - Concern 1 stays custom, with referenceable semantics [I].

### Gaps
- The ISO measure identifier format (25024 Annex E) and the 5259-2 §8 reporting fields were not seen. If 5259-2 §8.2 defines a measure-information record, it could become a referenced structure for OORS results. This needs the full text.
- ISO 8000-61/-110/-115 and 5259-3/-4/-5 were unreachable.
