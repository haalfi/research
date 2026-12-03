# Interface-description and protocol standards (HTTP, query, SQL, event) as set candidates

Track 02 of "Consumer-side data interface contracts extended". Access date for every source: 2026-12-03.
Labels: [F] first-hand spec text (or first-hand test/metadata), [S] secondary, [I] inference.
Coverage classes: N native · SE standardised extension · C custom · — none.
Already in the set (not re-judged): ODCS v3.2.0, OpenAPI 3.2, Arazzo 1.1, RFC 9110, RFC 9530.
Already examined (not repeated): CloudEvents, RFC 3229, RFC 5005, Debezium, OData delta payload.
Downloads are in the scratchpad `t2/` folder only.

## OData v4.01 / v4.02 and ISO/IEC 20802-1/-2: is `$metadata` (CSDL JSON + vocabularies) a usable interface contract?

### Takeaway
OData adds real, schema-validated semantics only for HTTP interfaces that *are* OData services. It gives a machine-readable model (CSDL JSON, with a published JSON Schema), a model-versioning rule, a metadata ETag, and change-tracking capability flags. It does not improve concerns 5, 6 (revision vs refusal), 7, 9 (population) or 10. The ISO editions are still the 2016 v4.0 texts. Use it as a referenced provider document, not as a new set member.

### Cited Findings
**Profile**
- Version: OData 4.01 is an OASIS Standard dated 23 April 2020 [F] — [Part 1 Protocol](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html).
- OData 4.02 Part 1 reached Committee Specification 01 on 20 October 2026. It is not yet an OASIS Standard [F] — [v4.02 Part 1](https://docs.oasis-open.org/odata/odata/v4.02/odata-v4.02-part1-protocol.md).
- ISO/IEC 20802-1:2016 is titled "Open data protocol (OData) v4.0 — Part 1: Core", edition 1, 2016-12. ISO says it was "last reviewed and confirmed in 2025" (stage 90.93, 2025-05-10), and no revision is shown [F, ISO catalogue page] — [ISO 69208](https://committee.iso.org/standard/69208.html?browse=ics).
- ISO/IEC 20802-2:2016 ("OData JSON Format", v4.0) has the same status: confirmed 2025, no revision [F] — [ISO 69209](https://committee.iso.org/standard/69209.html?browse=ics). The iso.org pages returned 403 to curl; I read the committee.iso.org mirror.
- So **ISO was not revised to 4.01** [F/I]. A search also found no ISO counterpart for 4.01 [S] — [OASIS press release on the ISO approval](https://oasis-open.org/news/pr/iso-iec-jtc-1-approves-oasis-odata-standard-for-open-data-exchange).
- Governance: OASIS OData TC [F, spec front matter]. Cadence: 4.0 (2014) → 4.01 (2020) → 4.02 CS01 (2026), roughly every 6 years [F dates / I cadence].
- **CSDL JSON has a published JSON Schema.** §2.3: "The structure of CSDL JSON documents can be verified with the JSON Schema [OData-CSDL-Schema]". The schema "only defines the shape of a well-formed CSDL JSON document"; the prose rules take precedence [F] — [CSDL JSON 4.01 §2.3](https://docs.oasis-open.org/odata/odata-csdl-json/v4.01/odata-csdl-json-v4.01.html). Schema file: [csdl.schema.json](https://docs.oasis-open.org/odata/odata-csdl-json/v4.01/os/schemas/csdl.schema.json). It is draft-04 [F].
- My test [F]: the official Core vocabulary JSON (`Org.OData.Core.V1.json`) validates against `csdl.schema.json` with Python `jsonschema` (Draft4Validator), with 0 errors.
- Python tooling: `pyodata` 1.12.2 (2026-11-04) [F PyPI]. Its description lists only "OData V2" as supported [F PyPI] — [pyodata](https://pypi.org/project/pyodata/). Also `python-odata` 0.8.1 and `odata-query` 1.0.1 (a `$filter` parser) [F PyPI]. I found no Python CSDL-JSON semantic validator. Generic `jsonschema` covers shape only [I].
- Adoption: ISO adoption plus OASIS TC-maintained vocabularies [F]. I collected no first-hand adopter list (gap).

**Spec facts relevant to the concerns**
- Model as contract [F]: "The Data Model exposed by an OData Service defines a contract between the OData service and its clients."
  - Breaking changes ("removing properties, changing the type …, adding or removing key properties") require a new service root or `Core.SchemaVersion` with `$schemaversion` requests.
  - Additions such as "a property that is nullable or has a default value" are "safe".
  - Source: [4.01 §5.2 Model Versioning](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html); [4.02 §5.2](https://docs.oasis-open.org/odata/odata/v4.02/odata-v4.02-part1-protocol.html#ModelVersioning).
- `Core.SchemaVersion` [F]: "Services MAY use semantic versioning, but clients MUST NOT assume this is the case." `Core.Revisions` has `RevisionKind` = Added | Modified | Deprecated — [Core vocabulary](https://github.com/oasis-tcs/odata-vocabularies/blob/main/vocabularies/Org.OData.Core.V1.json).
- Metadata ETag [F]: an ETag "MAY also be returned on a metadata document request". Clients "can also compare the value of the ETag header returned from a metadata document request to the metadata ETag returned in a response in order to verify the version of the metadata used to generate that response" — [4.01 §8.3.2](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html); [4.02 §8.3.2](https://docs.oasis-open.org/odata/odata/v4.02/odata-v4.02-part1-protocol.html#HeaderETag).
- Entity ETags [F]:
  - "Each entity has its own ETag value that MUST change when" the entity changes.
  - Weak ETags are recommended; "A strong ETag MUST change whenever the representation of an entity changes".
  - Source: [4.01 §11.4.1.1](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html); [4.02](https://docs.oasis-open.org/odata/odata/v4.02/odata-v4.02-part1-protocol.html#UseofETagsforAvoidingUpdateConflicts).
- `Core.OptimisticConcurrency` [F]: "A non-empty collection contains the set of properties that are used to compute the ETag. An empty collection means that the service won't tell how it computes the ETag."
- `Core.ContentID` [F]: "A unique identifier for nested entities within a request". It is request-scoped (batch), not delivery identity.
- `Capabilities.ChangeTracking` [F]:
  - `Supported` = "odata.track-changes preference is supported";
  - plus `FilterableProperties` and `ExpandableProperties`;
  - source: [Capabilities vocabulary](https://github.com/oasis-tcs/odata-vocabularies/blob/main/vocabularies/Org.OData.Capabilities.V1.json).
- Other Capabilities terms [F]: `TopSupported`, `SkipSupported`, `AsynchronousRequestsSupported` and `BatchSupport`. **No term for page size, rate limits or retries** [F, term list scanned].
- Validation vocabulary [F]: `Pattern`, `Minimum`, `Maximum`, `Exclusive`, `AllowedValues`, `Constraint`, … These overlap ODCS property constraints [I].
- Measures vocabulary [F]: `ISOCurrency`, `Unit`, `UNECEUnit`.
- `odata.maxpagesize` [F]: a client preference. When a collection exceeds it, it "SHOULD be a partial set of the results with a next link". The service "MAY include a Preference-Applied response header" with the size applied — [4.01 §8.2.8.5](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html).
- `Retry-After` [F]: "A service MAY include a Retry-After header … in 202 Accepted and in 3xx Redirect responses". It is for async polling, not error retry. 4.02 is unchanged — [4.01 §8.3.7](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html); [4.02 §8.3.7](https://docs.oasis-open.org/odata/odata/v4.02/odata-v4.02-part1-protocol.html#HeaderRetryAfter).
- `odata.track-changes` [F]: requests a delta link; "MUST be specified on the initial request" — [4.02 §8.2.8.9](https://docs.oasis-open.org/odata/odata/v4.02/odata-v4.02-part1-protocol.html#Preferencetrackchangesodatatrackchanges). The delta payload was already examined earlier.
- **ODCS link point** [F]:
  - ODCS v3.2.0 `servers[].type: api` allows only `location` (a URI) — [ODCS schema](https://raw.githubusercontent.com/bitol-io/open-data-contract-standard/main/schema/odcs-json-schema-v3.2.0.json).
  - `$metadata` can therefore be referenced only through `authoritativeDefinitions` (schema/property or root level) or `customProperties`. The verified report found server-level `authoritativeDefinitions` is not allowed.

**Per-concern table**

| # | Class | What | Spec section | Label |
|---|---|---|---|---|
| 3 | N(p), OData services only | Request shape (query options, `maxpagesize`, `track-changes`) in URL conventions + Prefer | [4.01 §8.2.8](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html) | F |
| 3 | — | Schedules and timing tolerance | (none in protocol or vocabularies) | F scan |
| 5 | — | `Retry-After` only for 202/3xx async polling; no retry-limit term | [§8.3.7](https://docs.oasis-open.org/odata/odata/v4.02/odata-v4.02-part1-protocol.html#HeaderRetryAfter) | F |
| 6 | N(p) | Entity ETag MUST change on change; `Core.OptimisticConcurrency` names the ETag inputs; metadata ETag identifies the model version. No delivery identity and no revision-vs-refusal rule | [§8.3.2](https://docs.oasis-open.org/odata/odata/v4.02/odata-v4.02-part1-protocol.html#HeaderETag), [§11.4.1.1](https://docs.oasis-open.org/odata/odata/v4.02/odata-v4.02-part1-protocol.html#UseofETagsforAvoidingUpdateConflicts) | F |
| 7 | — | No publication time or order; ETag is change-only (same as RFC 9110) | ibid. | F/I |
| 9 | N(p) | Entity model (CSDL) gives the shape of each entity set; paging partial set + next link; population "whole" only via the delta mechanism already examined | [CSDL JSON](https://docs.oasis-open.org/odata/odata-csdl-json/v4.01/odata-csdl-json-v4.01.html), [§8.2.8.5](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html) | F |
| 10 | — | Error payload has no fault class (not re-read in depth; 4.01 JSON §21 error object) | — | I (gap) |
| Interface-version semantics | N | Model Versioning: safe vs breaking changes; `Core.SchemaVersion`, `Core.Revisions` | [§5.2](https://docs.oasis-open.org/odata/odata/v4.02/odata-v4.02-part1-protocol.html#ModelVersioning) | F |

### Inferences
- OData overlaps OpenAPI for HTTP interface description and overlaps ODCS for the shape of the dataset. Adding it as a set member would break the "fewest overlapping models" rule [I].
- Use it as a **provider-published referenced document**: pin the provider's `$metadata` (CSDL JSON) by URL plus its metadata ETag. Validate its shape with `csdl.schema.json` [I].
- The §5.2 safe-vs-breaking list is a reusable written rule for mapping provider model changes to our contract semver (minor vs major). It is referenceable semantics for the overlay, not a new document [I].

### Gaps
- No first-hand adopter list collected.
- I did not read the OData JSON Format error-object section in full. The concern-10 "—" is inference.
- No Python OData V4 client checked first-hand beyond PyPI metadata.

## AsyncAPI 3.x: does it beat CloudEvents for our change log and event interfaces (concerns 6, 7)?

### Takeaway
AsyncAPI 3.1.0 is the event-side analogue of OpenAPI. Its value is a schema-validated description of channels, message header and payload schemas, Kafka topic/key and correlation-id location. It has no semantics for duplicate identity, revision order, publication time or retries. So it does **not** beat CloudEvents for concerns 6 and 7. It complements CloudEvents: it can *declare* that a message carries CloudEvents `id`/`source`/`time`/`sequence`. Arazzo 1.1 already sequences AsyncAPI operations. AsyncAPI is worth adding only if a change-log or event interface needs a machine-readable channel description.

### Cited Findings
- Version: AsyncAPI 3.1.0 is the current tag (tags v3.0.0, v3.0.1, v3.1.0). The v3.1.0 tag commit is dated 2026-01-31 [F git metadata] — [spec v3.1.0](https://www.asyncapi.com/docs/reference/specification/v3.1.0). The spec file header reads "Version 3.1.0" and the license is Apache 2.0 [F].
- Governance: Linux Foundation project (AsyncAPI Initiative) [S]. The spec credits the OpenAPI Initiative for part of the content [F].
- Official JSON Schema: `asyncapi/spec-json-schemas` ships `3.1.0.json` with `$schema` draft-07 [F] — [repo](https://github.com/asyncapi/spec-json-schemas).
- Python: `asyncapi-python` 0.3.1 is code generation [F PyPI]. `asyncapi-schema-pydantic` 1.0.1 covers v2 only [F PyPI]. Validating a 3.1 document needs generic `jsonschema` with the official schema [I].
- Message Object fields [F]: `headers` (schema, "MUST be a map of key-value pairs"), `payload`, `correlationId`, `contentType`, `bindings`, `traits` — [Message Object](https://www.asyncapi.com/docs/reference/specification/v3.1.0#messageObject).
- Correlation ID [F]: "An object that specifies an identifier at design time that can used for message tracing and correlation". `location` is a runtime expression, e.g. `$message.header#/correlationId` — [Correlation ID Object](https://www.asyncapi.com/docs/reference/specification/v3.1.0#correlationIdObject). It locates an id but says nothing about uniqueness or duplicates [F/I].
- A full-text grep of the 3.1.0 spec for retry, idempotent, ordering, duplicate and delivery found no matches [F]. The only "sequence" hit is the `binary` format definition.
- Bindings repository: 23 protocol bindings (kafka, amqp, http, mqtt, sqs, …) [F] — [bindings](https://github.com/asyncapi/bindings).
- Kafka binding 0.5.0 [F] — [kafka binding](https://github.com/asyncapi/bindings/blob/master/kafka/README.md):
  - Channel: `topic`, `partitions`, `replicas`, `topicConfiguration` with `cleanup.policy`, `retention.ms`, `delete.retention.ms`, `max.message.bytes`.
  - Operation: `groupId`, `clientId`.
  - Message: `key` (schema), `schemaIdLocation`, `schemaLookupStrategy`.
- ODCS has a `kafka` server type with only `host`, `format`, `encoding` [F, ODCS schema]. AsyncAPI is richer on channel, key and headers [I].

**Per-concern table**

| # | Class | What | Spec section | Label |
|---|---|---|---|---|
| 3 | N(p) | Operation/channel/message shape; no schedule or timing | [Operation Object](https://www.asyncapi.com/docs/reference/specification/v3.1.0#operationObject) | F |
| 5 | — (in AsyncAPI); N via Arazzo 1.1 steps | — | (grep: no retry) | F |
| 6 | C (`x-`) / N(p) shape only | Can declare a header schema that *requires* an id field, but there are no duplicate or revision semantics | [Message Object](https://www.asyncapi.com/docs/reference/specification/v3.1.0#messageObject) | F/I |
| 7 | N(p) declared, meaning C | Header schema can require a time/sequence header; meaning comes from CloudEvents | ibid. | F/I |
| 9 | N(p) | Payload schema, Kafka `key`, `cleanup.policy` (e.g. compact) | [kafka binding](https://github.com/asyncapi/bindings/blob/master/kafka/README.md) | F |
| 10 | — | — | — | F scan |
| Change-log type | N(p) | Channel + message + Kafka binding describe the log interface; no CDC envelope semantics | — | F/I |

### Inferences
- For concerns 6 and 7, CloudEvents stays the semantics source. AsyncAPI only declares where the fields are [I].
- AsyncAPI overlaps ODCS for the payload schema. Keep the shape in ODCS and use AsyncAPI only for channel/binding/header facts [I].

### Gaps
- No first-hand adoption figures.
- The governance label comes from memory, not read [S].

## CNCF xRegistry: schema, endpoint and message registries

### Takeaway
xRegistry is still at 1.0-rc4. It is a registry **service** model with a REST API, not a contract document format. Its useful ideas are a `compatibility` enum (backward/forward/full, transitive) and endpoint `usage`. It does not address concerns 3, 5, 6, 7, 9 or 10. Reject for now; revisit at 1.0 final.

### Cited Findings
- Status: core, endpoint, message and schema specs are all "Version 1.0-rc4". Tags are v1.0-rc1…rc4 [F] — [README](https://github.com/xregistry/spec/blob/main/README.md), [core spec](https://github.com/xregistry/spec/blob/main/core/spec.md).
- Governance [F]: "first developed under the CloudEvents project, and in April 2023 it was split into its own project". It shares meetings with the CNCF Serverless WG. Reference server, `xrcg` codegen and viewer exist. No PyPI package named `xregistry` [F PyPI].
- `compatibility` attribute [F]:
  - values `backward`, `backward_transitive`, `forward`, `forward_transitive`, `full`, `full_transitive`;
  - "this specification makes no statement as to which parts of the Version data are examined for compatibility";
  - source: [core §compatibility](https://github.com/xregistry/spec/blob/main/core/spec.md).
- Endpoint `usage` = `subscriber` | `consumer` | `producer` [F] — [endpoint spec](https://github.com/xregistry/spec/blob/main/endpoint/spec.md). It also has `protocoloptions` for HTTP/AMQP/MQTT/KAFKA/NATS and an `envelope` (`CloudEvents/1.0`).
- Message definitions [F]: `basemessage`, `envelope`, `envelopemetadata`, `dataschemaformat`, `dataschema`, `dataschemauri` — [message spec](https://github.com/xregistry/spec/blob/main/message/spec.md).

| # | Class | Note | Label |
|---|---|---|---|
| 3, 5, 6, 7, 9, 10 | — | No fields for these concerns | F scan of headings |
| Interface versioning | N(p) | `compatibility` enum + `ancestorid` lineage | F |

### Inferences
- The compatibility vocabulary duplicates what our semver plus git review already do. A registry server is out of scope (implementation) [I].

### Gaps
- No first-hand date for rc4. No adoption evidence collected.

## IETF HTTP work 2021–2026 for concerns 3, 5, 6, 7, 10 (status as of 2026-12-03)

### Takeaway
Published RFCs: 9457, 9745, 8594, 9651, 9111, 9264, 9727, 9530. Two digest drafts are in the RFC Editor queue. The idempotency-key and rate-limit drafts are still WG documents (not RFCs). For concern 7, nothing new gives a publication time. For concerns 5 and 3, the RateLimit draft gives standard *values* (quota, window) that OpenAPI can declare as headers once it is an RFC. For concern 6, the Idempotency-Key fingerprint rule is the closest standard text to "same key, different bytes ⇒ refuse". It is request-side. For concern 10, RFC 9457 problem types give a registry of *type URIs*, not a fault side.

### Cited Findings
**Status table** [F, rfc-editor.org headers and datatracker API]

| Document | Status 2026-12-03 | Category |
|---|---|---|
| [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) Problem Details | RFC, July 2023, obsoletes RFC 7807 | Standards Track |
| [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) Deprecation header | RFC, March 2025 | Standards Track |
| [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594) Sunset header | RFC, May 2019 | Informational |
| [RFC 9651](https://www.rfc-editor.org/rfc/rfc9651) Structured Fields | RFC, Sept 2024 (adds Date and Display String types, §3.3.7–3.3.8) | Standards Track |
| [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) Caching | RFC, 2022 | Standards Track |
| [RFC 9264](https://www.rfc-editor.org/rfc/rfc9264) Linkset | RFC, July 2022 | Standards Track |
| [RFC 9727](https://www.rfc-editor.org/rfc/rfc9727) api-catalog | RFC, June 2025 | Standards Track |
| [draft-ietf-httpapi-idempotency-key-header-09](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) | WG Document, rev 09 of 2026-11-21, expires 2027-05-25; IESG "I-D Exists" | intended Standards Track |
| [draft-ietf-httpapi-ratelimit-headers-12](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/) | WG Document, rev 12 of 2026-11-20; IESG "I-D Exists" | intended Standards Track |
| [draft-ietf-httpapi-digest-fields-problem-types-06](https://datatracker.ietf.org/doc/draft-ietf-httpapi-digest-fields-problem-types/) | RFC Editor Queue (IESG state 17), 2026-11-19 | intended Standards Track |
| [draft-ietf-httpbis-unencoded-digest-05](https://datatracker.ietf.org/doc/draft-ietf-httpbis-unencoded-digest/) | RFC Editor Queue, 2026-11-19 | — |
| draft-ietf-httpapi-rest-api-mediatypes-09 | In WG Last Call | — |

**Content**
- RFC 9457 §3.1.1 [F]: "Consumers MUST use the "type" URI … as the problem type's primary identifier"; it defaults to "about:blank".
  - §4.2 creates the "HTTP Problem Types" registry, policy "Specification Required".
  - Source: [RFC 9457 §4.2](https://www.rfc-editor.org/rfc/rfc9457#section-4.2).
- IANA HTTP Problem Types registry (updated 2026-06-26) [F] — [registry](https://www.iana.org/assignments/http-problem-types/http-problem-types.xml). Entries:
  - `about:blank`;
  - `#date` ("Date Not Acceptable");
  - `#ohttp-key`;
  - `#digest-unsupported-algorithms`, `#digest-invalid-values`, `#digest-mismatched-values` (registered from the digest problem-types draft).
  - No fault-side classification exists in the registry.
- Digest problem types draft §1 [F]: RFC 9530 and the unencoded-digest draft "do not specify … any specific behavior for error handling relating to integrity". The draft defines three problem types "to express common problems that occur when handling integrity … fields on the server" — [draft §3](https://www.ietf.org/archive/id/draft-ietf-httpapi-digest-fields-problem-types-06.txt). They are server-side (the server receives bad digests). We could reuse them as *labels* for our own digest-mismatch outcomes [I].
- Idempotency-Key draft-09 [F] — [§2.2–2.7](https://www.ietf.org/archive/id/draft-ietf-httpapi-idempotency-key-header-09.txt):
  - The key "MUST be unique and MUST NOT be reused with" a different request.
  - Expiry: "The resource SHOULD define such expiration policy and publish it in the documentation".
  - Fingerprint: if it matches, "the request is a duplicate"; if it "does not match, the resource fails the request". Reuse with a different payload ⇒ "SHOULD reply with an HTTP 422".
  - A resource without fingerprints "cannot detect a key reused with a different payload".
- RateLimit draft-12 [F] — [§2, §3, §7, §8](https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.txt):
  - `RateLimit-Policy` items carry `q` (quota), `w` (window seconds) and partition key, e.g. `burst;q=100;w=60,"daily";q=1000;w=86400`.
  - "If a response contains both the RateLimit and Retry-After fields, the Retry-After field MUST take precedence".
  - Policy details "are informative and MAY be ignored".
  - It defines problem types `quota-exceeded` (429), `temporary-reduced-capacity` (503) and `abnormal-usage-detected`.
- RFC 9745 §2.1 [F]: Deprecation "conveys the deprecation date, which may be in the future … or in the past".
- RFC 8594 §3 [F]: Sunset says "a resource is expected to become unresponsive at a specific point in time". Both cover interface lifecycle, not data concerns.
- RFC 9111 §5.1 [F]: `Age` is "the sender's estimate of the time since the response was generated or successfully validated at the origin server". This is cache freshness, not provider publication time — [RFC 9111 §5.1](https://www.rfc-editor.org/rfc/rfc9111#section-5.1).
- RFC 9727 [F]: `/.well-known/api-catalog` returns a Linkset (RFC 9264) with an api-catalog profile URI. This is discovery of a provider's API descriptions (`service-desc`) [F/I].
- Retry-After: [RFC 9110 §10.2.3](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3) is already in the set; not re-read.

**Per-concern table**

| # | Standard | Class | Note | Label |
|---|---|---|---|---|
| 3 | RateLimit draft-12 | SE(p) once RFC; draft today | Provider quota and window values; OpenAPI declares the headers | F |
| 5 | RateLimit draft + RFC 9110 Retry-After | Referenced semantics (Retry-After precedence) | Not a retry *limit* | F |
| 6 | Idempotency-Key draft-09 | Referenced semantics only | Key + fingerprint ⇒ duplicate or 422 refusal; request-side (our POSTs), not delivery identity | F/I |
| 7 | RFC 9111 Age, RFC 9110 Date/Last-Modified | — for publication time | Cache/modification times only | F |
| 10 | RFC 9457 + registry; digest and ratelimit problem types | Standardised *value set* for error types; fault side — | `type` URI is the primary id | F |
| Lifecycle | RFC 9745, RFC 8594 | N | Deprecation and sunset dates of the provider's resource | F |
| Discovery | RFC 9727 + 9264 | N | Where provider API descriptions live | F |

### Inferences
- None of these moves a concern to native in our set. They are value sources for the overlay:
  - RFC 9457 type URIs as a `failureType` attribute next to our fault class;
  - the RateLimit `q`/`w` vocabulary for request pacing;
  - Deprecation/Sunset dates as observed facts in evidence.
- RFC 9745 and RFC 8594 are already Standards Track or published. OpenAPI 3.2 can declare them as response headers with no new document [I].
- The idempotency-key and rate-limit drafts have had 9–12 revisions since 2021. Treat them as unproven until RFC [I].

### Gaps
- I did not test whether OpenAPI tooling has special support for RateLimit headers.
- RFC 9110 §10.2.3 was not re-read (already in the set).

## SQL query interface: ISO/IEC 9075 INFORMATION_SCHEMA and SQL:2011 temporal tables; Arrow Flight SQL, ADBC, Substrait; GraphQL; JSON:API

### Takeaway
No candidate here is a declarative, schema-validated **interface description** for a SQL query interface.
- ISO 9075-11 INFORMATION_SCHEMA is a runtime catalogue: the database describes itself. We can read it to check our ODCS schema, but it is not a contract format.
- SQL:2011 gives the canonical **valid-time vs transaction-time** semantics (application-time vs system-time periods). These are the best referenceable definitions for concern 1 and for "as of" reads in concern 7. They cost money and are not a document type.
- Flight SQL, ADBC and Substrait are protocols or APIs with runtime metadata calls only.
- GraphQL September 2026 SDL is a real query-API contract. It newly gives a two-way fault hint: request error = "typically the fault of the requesting client"; execution error = "typically the fault of a GraphQL service". This is relevant to concern 10.
- JSON:API 1.1 is a payload convention without an interface description.

### Cited Findings
**ISO/IEC 9075 (SQL)**
- ISO/IEC 9075-11:2023 "Information and definition schemas (SQL/Schemata)", fifth edition 2023-06, "cancels and replaces the fourth edition (ISO/IEC 9075-11:2016)" [F, official preview PDF] — [VDE preview](https://www.vde-verlag.de/iec-normen/preview-pdf/info_isoiec9075-11%7Bed5.0%7Den.pdf).
- Scope [F]: "an Information Schema and a Definition Schema that describes … The structure and integrity constraints of SQL-data … The features and subfeatures of the ISO/IEC 9075 series, and the support that each of these has in an SQL-implementation".
- Views include `TABLES` (6.65), `COLUMNS` (6.22), `KEY_COLUMN_USAGE` (6.34), `TABLE_CONSTRAINTS` (6.62) and `PERIODS` (6.39) [F, TOC].
- Full normative text is paywalled. The ANSI preview returned 403 → **unreachable**; the VDE preview was reachable (front matter only).
- SQL:2011 temporal (secondary: paper by IBM's SQL standards participants) [S] — [Kulkarni & Michels, SIGMOD Record 41(3), 2012](https://sigmodrecord.org/publications/sigmodRecord/1209/pdfs/07.industry.kulkarni.pdf):
  - "valid time, the time period during which a row is regarded as correctly reflecting reality by the user";
  - "transaction time, the time period during which a row is committed to or recorded in the database";
  - "transaction time support is provided by system-versioned tables … valid time support is provided by tables containing an application-time period";
  - the system-time period name is `SYSTEM_TIME`; SQL:2011 "has adopted a closed-open period model"; `FOR PORTION OF` updates.
  - The 9075-2 normative text was not read (paywalled) → semantics are [S].

**Arrow Flight SQL / ADBC / Substrait**
- Flight SQL: "a protocol for interacting with SQL databases" over Arrow Flight [F] — [Flight SQL](https://arrow.apache.org/docs/format/FlightSql.html).
  - Metadata comes at runtime via `CommandGetTables`, `CommandGetPrimaryKeys`, `CommandGetSqlInfo`, `CommandGetXdbcTypeInfo` [F] — [FlightSql.proto](https://raw.githubusercontent.com/apache/arrow/main/format/FlightSql.proto).
  - SqlInfo includes `FLIGHT_SQL_SERVER_READ_ONLY` and transaction support [F].
  - No declarative description document exists [F/I].
- ADBC: "The ADBC specification is currently at version 1.1.0" [F] — [ADBC](https://arrow.apache.org/docs/format/ADBC.html). It is a client API, not a contract. Python: `adbc-driver-manager` / `adbc-driver-flightsql` 1.13.0 (2026-10-26), `pyarrow` 26.0.1 [F PyPI].
- Substrait: "a format for describing compute operations on structured data" [F] — [substrait.io](https://substrait.io/). It is a query plan, not an interface contract. `substrait` 0.37.1 on PyPI [F].

**GraphQL**
- Editions: September 2026 is the Latest Release (2026-11-12). Earlier: September 2025 (2025-09-03) and October 2021 [F] — [spec.graphql.org](https://spec.graphql.org/). It is a deliverable of the GraphQL Specification Project (Joint Development Foundation), under the OWFa 1.0 license [F].
- Errors [F] — [Sept 2026 §7.1.6](https://spec.graphql.org/September2026/#sec-Errors):
  - "A request error is typically the fault of the requesting client." The response "must be a request error result"; "data" "must not be present".
  - "An execution error is typically the fault of a GraphQL service." It produces "partial response data". The failed position "must not be present within the response "data" entry (except null)".
  - Execution errors were formerly called "field error".
- SDL: `@deprecated` and `@oneOf`, plus introspection (§4) [F]. Python: `graphql-core` 3.3.2 (2026-11-06) [F PyPI].

**JSON:API 1.1**
- "This page presents an archived copy of JSON:API version 1.1. None of the normative text on this page will change"; "never remove, only add strategy" [F] — [JSON:API 1.1](https://jsonapi.org/format/1.1/).
- Profiles: "A profile MUST NOT alter or remove processing rules" [F].
- No per-API schema description language [F scan / I].

**Per-concern table**

| # | Candidate | Class | Note | Label |
|---|---|---|---|---|
| 1 | SQL:2011 periods | Referenced semantics (paid text) | Valid time vs transaction time; closed-open | S |
| 7 | SQL:2011 system-versioning | Referenced semantics | System-time start = when the provider recorded the row; enables `AS OF` reads of a revision | S/I |
| 9 | INFORMATION_SCHEMA | Runtime check source | Compare provider catalogue to ODCS schema | F scope / I use |
| 10 | GraphQL Sept 2026 §7.1.6 | Referenced semantics, two-way | Request error ⇒ client; execution error ⇒ service; partial data | F |
| 9 | GraphQL | N(p) | `data` null at error positions vs value; partial results | F |
| SQL-interface type | Flight SQL, ADBC, Substrait | — as contract | Protocols/APIs only | F/I |

### Inferences
- For the SQL interface, ODCS (server `type` such as `postgres`/`trino` + schema) stays the contract. INFORMATION_SCHEMA is what a Python check reads to verify it [I].
- For concern 1, cite SQL:2011's two time dimensions as the overlay's definitions (`validFrom`/`validTo` = application time; `recordedAt` = system time). This matches the earlier `dct:valid` choice and adds a database-native definition [I].
- GraphQL's error split is the second standard after RFC 9110 that states fault side in normative text. It still lacks "expected absence" [I].

### Gaps
- ISO 9075-2 and 9075-11 normative text are unreachable (paid). The SQL:2011 semantics rest on a secondary paper.
- No check whether the ISO 9075 series has a JSON/YAML description of INFORMATION_SCHEMA (ISO 9075-11 §6.1 "Information Schema digital artifact" is a lead; not read).

## Change log: is there an open standard for a CDC envelope? (brief)

### Takeaway
I found none. CloudEvents (already examined) has no CDC extension. Debezium is a project format. AsyncAPI can describe the topic but not CDC semantics.

### Cited Findings
- CloudEvents documented extensions [F] — [extensions README](https://github.com/cloudevents/spec/blob/main/cloudevents/extensions/README.md):
  - Auth Context, BAM, Data Classification, Dataref, Deprecation, Distributed Tracing, Expiry Time, OPC UA, Partitioning, Recorded Time, Sampling, Sequence, Severity;
  - no CDC/change extension.
- Search found no CDC envelope proposal. Debezium emits CloudEvents with `io.debezium`-prefixed extension attributes [S] — [Red Hat Debezium docs](https://docs.redhat.com/ja/documentation/red_hat_build_of_debezium/2.3.7/html/debezium_user_guide/emitting-debezium-change-event-records-in-cloudevents-format).

### Inferences
- The change-log contract stays: ODCS (dataset) + CloudEvents semantics (id/source/time/sequence). Add AsyncAPI 3.1 + Kafka binding only if the channel needs describing [I].

### Gaps
- OpenLineage and Kafka Connect were not re-checked first-hand for a CDC envelope. The earlier run found OpenLineage has no population/CDC semantics.

## Retry policy description beyond Arazzo (concern 5): Serverless Workflow / Open Workflow DSL 1.x

### Takeaway
Yes. The Open Workflow DSL 1.1.0 (formerly CNCF Serverless Workflow) expresses retry limits natively, reusably and schema-validated:
- `limit.attempt.count`, `limit.attempt.duration`, `limit.duration`;
- `delay`;
- `backoff` constant/exponential/linear;
- `jitter` from/to;
- reusable `use.retries` with JSON Schema 2020-12.

I validated a sample policy against `$defs/retryPolicy` first-hand. Limits:
- backoff kinds have no parameters in the schema;
- retry conditions are jq runtime expressions;
- the Python SDK only supports spec 0.8;
- adopting it means borrowing one `$def` from a workflow schema.

It is the best standardised source for *non-HTTP* retry limits (SFTP, object store, SQL), where Arazzo does not apply. Its Standard Error Types also give a reusable error-type value set for concern 10.

### Cited Findings
- Name and status [F] — [README](https://github.com/serverlessworkflow/specification/blob/main/README.md):
  - The repo now presents itself as "Open Workflow Specification", hosted by CNCF; "approved as a Cloud Native Sandbox level project on July 14, 2020".
  - Tags: v1.0.0-alpha…, v1.0.1, v1.0.2, v1.0.3, v1.1.0 [F git]. Latest main commit is 2026-11-24 [F].
  - The DSL reference title is "Open Workflow DSL - Reference".
- Schema [F]: `$id: https://open-workflow-specification.org/schemas/1.1.0/workflow.yaml` (HTTP 200), `$schema` draft 2020-12. `$defs/retryPolicy` uses `unevaluatedProperties: false`.
- Retry [F] — [DSL reference §Retry](https://github.com/serverlessworkflow/specification/blob/main/dsl-reference.md#retry):
  - `when`/`exceptWhen` (runtime expressions), `delay` (duration), `limit`, `backoff`, `jitter`.
  - Retry Limit: "`attempt.count` … The maximum attempts count"; "`attempt.duration` … The duration limit, if any, for all retry attempts"; "`duration` … The maximum duration, if any, during which to retry a given task".
  - Jitter `from`/`to` (both required).
  - Backoff constant/exponential/linear; the schema types each only as `object` [F, schema].
- Reusable components [F]: "retries | map[string, retryPolicy] | A name/value mapping of the workflow's reusable retry policies".
- Schedule [F]: `every`, `cron`, `after`, `on` (events). There is no tolerance or calendar field — [§Schedule](https://github.com/serverlessworkflow/specification/blob/main/dsl-reference.md#schedule). There is also a `timeout` definition (§Timeout) [F, heading].
- Error [F] — [§Error](https://github.com/serverlessworkflow/specification/blob/main/dsl-reference.md#error):
  - "Problem Details RFC compliant" (`type`, `status`, `instance`, `title`, `detail`).
  - Standard Error Types under `https://open-workflow-specification.org/spec/1.0.0/errors/`: `configuration` (400), `validation` (400), `expression` (400), `authentication` (401), `authorization` (403), `timeout` (408), `communication` (500), `runtime` (500).
  - Standard error types "serve the purpose of categorizing errors consistently across different runtimes".
- My test [F]: validated against `$defs/retryPolicy` with Python `jsonschema` Draft202012Validator.
  - `{delay:{seconds:30}, backoff:{exponential:{}}, limit:{attempt:{count:5}, duration:{minutes:30}}, jitter:{from:{seconds:1}, to:{seconds:5}}}` → valid.
  - `{limit:{attempt:{count:"five"}}, maxRetries:3}` → 2 errors (type and unevaluated property).
- Python SDK: `serverlessworkflow-sdk` 1.0.0 (2022-04-12) [F PyPI]. Its README says it "conforms to the Serverless Workflow specification v0.8" [F] — [sdk-python README](https://raw.githubusercontent.com/serverlessworkflow/sdk-python/main/README.md). So there is no 1.x Python SDK; validation is via generic `jsonschema` (works, tested).

**Per-concern table**

| # | Class (if we `$ref` its `retryPolicy` from the overlay schema) | Spec section | Label |
|---|---|---|---|
| 3 | N(p): `every`/`cron`/`after` schedule; per-task `timeout`; no tolerance window | [§Schedule](https://github.com/serverlessworkflow/specification/blob/main/dsl-reference.md#schedule), [§Timeout](https://github.com/serverlessworkflow/specification/blob/main/dsl-reference.md#timeout) | F |
| 5 | **SE**: retry count, total duration, delay, backoff kind, jitter; reusable and schema-validated | [§Retry](https://github.com/serverlessworkflow/specification/blob/main/dsl-reference.md#retry) | F + test |
| 10 | Standardised value set (error types: validation, communication, timeout, …); no fault side | [§Standard Error Types](https://github.com/serverlessworkflow/specification/blob/main/dsl-reference.md#standard-error-types) | F |

### Inferences
- Compared with Arazzo 1.1 (`retryAfter`, `retryLimit`; HTTP/AsyncAPI steps only, per the earlier report):
  - Open Workflow adds a total-duration limit, backoff and jitter;
  - it is protocol-agnostic.
- Overlay pattern: `retry: {$ref: "https://open-workflow-specification.org/schemas/1.1.0/workflow.yaml#/$defs/retryPolicy"}`. This moves concern 5 (non-HTTP) from **custom → standardised extension by reference** with no new document type.
  - Cost: pinning a YAML schema URL;
  - backoff parameters (factor, max) stay ours;
  - `when` expressions are jq, so we should restrict ourselves to `limit`/`delay`/`backoff`/`jitter`.
- Arazzo stays for HTTP sequences to avoid two retry models on one interface. Rule: Arazzo for OpenAPI/AsyncAPI steps; the Open Workflow `retryPolicy` for others [I].
- Governance risk: the 2026 rename (Serverless Workflow → Open Workflow) and a v0.8-only Python SDK [F/I].

### Gaps
- No release date read for v1.1.0. The schema changelog between 1.0.x and 1.1.0 was not read.
- No named adopters collected (README lists runtimes; not read).

## Candidates worth adding / rejected and why

### Takeaway
One addition qualifies under the brief's test (a): the **Open Workflow DSL 1.1 `retryPolicy`** as a referenced sub-schema for non-HTTP retries (concern 5: custom → standardised extension). Two others are conditional. Everything else is rejected, or kept as referenced value semantics for the overlay.

### Cited Findings
(see sections above; this section only aggregates)

### Inferences
**Add (scoped)**
1. **Open Workflow DSL 1.1 `$defs/retryPolicy`**, by `$ref` from the org overlay schema, for SFTP / object-store / SQL / change-log retries. Moves concern 5 (non-HTTP) to SE. Python `jsonschema` validates it (tested). Arazzo stays for HTTP.

**Conditional**
2. **AsyncAPI 3.1.0**, only for the change-log or event interfaces where the channel, key or header layout must be described. It mirrors OpenAPI's role. Concerns 6 and 7 still use CloudEvents semantics. Arazzo 1.1 already sequences AsyncAPI steps.
3. **OData CSDL JSON `$metadata`**, only for providers that are OData services. Reference it (URL + metadata ETag) via ODCS `authoritativeDefinitions`. Validate the shape with the OASIS `csdl.schema.json` (draft-04; tested). Reuse §5.2 Model Versioning as the written rule for "provider change ⇒ our semver bump".

**Referenced value semantics for the overlay (no new document)**
- RFC 9457 problem `type` URIs (+ IANA registry, digest problem types, Open Workflow Standard Error Types) as a `failureType` value set. Fault side stays custom.
- GraphQL Sept 2026 §7.1.6 request error = client fault and execution error = service fault; and RFC 9110 4xx/5xx. These are definitions for the custom failure-class enum (concern 10).
- SQL:2011 application-time vs system-time as definitions for concern 1 (valid vs knowledge time) and for "as of" reads (concern 7). [S]: the normative text is paid.
- RateLimit draft-12 `q`/`w` vocabulary for request pacing (concern 3). Not proven until RFC.
- Idempotency-Key draft-09 fingerprint rule ("same key, different payload ⇒ refuse 422") as wording for our revision-vs-refusal policy (concern 6). It is a draft and request-side.
- RFC 9745 Deprecation / RFC 8594 Sunset: declare them in OpenAPI and record them in evidence.

**Rejected**
- **ISO/IEC 20802-1/-2:2016**: v4.0 only, confirmed 2025, not revised to 4.01. Cite the OASIS 4.01 text instead.
- **xRegistry 1.0-rc4**: a registry service, not a contract format; release candidate; no concern moves.
- **Arrow Flight SQL, ADBC, Substrait**: protocols, APIs and plans with no declarative interface description.
- **ISO 9075-11 INFORMATION_SCHEMA as a contract**: a runtime catalogue. Use it as a check source only.
- **JSON:API 1.1**: payload convention with no interface description. Overlaps OpenAPI.
- **GraphQL SDL as a set member**: only if a provider is GraphQL. Then it is the provider's document, referenced like OData.
- **RFC 9111 / 9651 / 9264 / 9727**: no movement on concerns 3–10. 9651 gives typed header values (Date); 9727 is discovery.
- **CDC envelope standard**: none exists.

**Changes against the verified report** [I]:
- Concern 5 (non-HTTP): custom → SE by reference (Open Workflow `retryPolicy`).
- Concern 10: still custom. Its referenceable semantics grow (GraphQL fault split; RFC 9457 type registry).
- Concern 1: still custom. It gains the SQL:2011 definitions [S].
- Concerns 3, 6, 7, 9: unchanged class.

### Gaps
- Adoption evidence (named adopters) was not collected first-hand for any candidate in this track.
- ISO 9075 normative text is unreachable (paid).
- AsyncAPI and Open Workflow release dates rest on git tag/commit metadata, not release notes.
