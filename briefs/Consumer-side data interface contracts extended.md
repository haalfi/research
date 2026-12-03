# Follow-up: Consumer-side data interface contracts (extended search scope)

Same branch, new title "Consumer-side data interface contracts extended". Don't edit earlier reports or notes.
Same labels ([F] first-hand / [S] secondary / [I] inference). Research cutoff: 2026-12-03.

## User request (verbatim)

> It's about extending the original research search scope to get a set of standards used that can solve our needs
> as described in the original brief. ODCS is a sound basis, but other proven standards might be very good to add
> to the set of standards.

Trigger: the EU Rolling Plan page "Big data, open data and public sector information"
(interoperable-europe.ec.europa.eu, archived RP2021 edition) names standards neither earlier run examined
(ODRL, OData / ISO/IEC 20802, DCAT-AP family, Core Vocabularies, ADMS, NGSI-LD, DUV, ISO/IEC 38505, data spaces).

## Agreed scope

- Goal, context, the 11 concerns, coverage classes, "smallest" ordering and out-of-scope: unchanged from
  `briefs/Consumer-side data interface contracts.md`.
- ODCS v3 (+ ODPS) stays the baseline; no replacement sought.
- Widen the search for **proven** open standards that improve the set. A candidate qualifies if it
  (a) moves a concern from custom/none to native or standardised extension, (b) replaces something now in
  `customProperties`, or (c) removes overlap in the current recommended set.
- The EU Rolling Plan is one candidate source, not the framing. Also sweep ISO/IEC, IETF, W3C, OASIS, OGC,
  Linux Foundation / CNCF, finance (ISO 20022, FpML), statistics, health and the data-engineering ecosystem.
- "Proven": published, versioned spec, open governance, evidence of use (implementations, validators —
  Python preferred — named adopters).
- Standards already assessed are reopened only if a newer version or newly found spec text changes the verdict.
- RDF/JSON-LD standards are judged by the existing ordering, not excluded: an official JSON Schema / JSON
  serialisation competes equally; SHACL-only validation stays penalised.

## Bring back

- Updated concerns × standards matrix, changes against the verified report marked.
- Profiles of new standards (version, governance, cadence, validator tooling, adoption).
- Revised recommended minimal set, what stays custom and why.
- Updated composition example if the set changes.
- Every claim labelled first-hand or secondary.
