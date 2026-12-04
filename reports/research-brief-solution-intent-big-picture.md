# Where a multi-repository platform states its intent and its big picture

Brief: [`briefs/research-brief-solution-intent-big-picture.md`](../briefs/research-brief-solution-intent-big-picture.md)
Notes: [`research_notes/research-brief-solution-intent-big-picture/`](../research_notes/research-brief-solution-intent-big-picture/)
Research date: 2026-12-04. All verdicts rest on full texts fetched that day unless marked UNREACHABLE.
INFERENCE marks reasoning that goes beyond what a source says.

## 1. Bottom line

1. **Every mature practice keeps a short orienting layer above the binding material, and labels the difference.**
   arc42 (goals → constraints → strategy → ADRs), KEP and Google design docs (motivation, goals, non-goals before
   design), ISO drafting rules (informative Introduction, normative but requirement-free Scope), PEP 1 (Informational
   vs Process force), military commander's intent and legislative purpose clauses (§3.2) all do this. None mixes
   "why we exist" with "what you must do" in one undifferentiated text.
2. **Whether intent *binds* is contested, so it must be declared.** Law (Stack 2019 vs Scalia & Garner 2012), TOGAF
   ("Primacy of Principles" vs "no penalties prescribed") and Harmel-Law (principles may be overridden by a justified
   ADR) disagree. The workable resolution in the sources: intent that was formally *adopted* limits lower rules;
   unadopted vision text only orients. For this team that maps onto adoption by ADR, which it already uses for
   target pictures (INFERENCE).
3. **The parent's frame is taken over by reference, refined, never relaxed.** TOGAF 7's principle hierarchy
   ("informed by, and elaborate on"), arc42 Constraints ("cross-reference", "negotiate", don't silently deviate),
   Structurizr's system catalog (`workspace extends <url>`), Pichler (reuse the company vision or don't conflict),
   Google Cloud's control taxonomy (guardrails non-negotiable, golden paths defaultable), military intent that "nests
   within the commander's intent two levels up", and EU law (tighten compatibly and notify, never loosen) agree.
4. **Big picture: split by scope, one home for the solution layer.** Component docs stay next to code; the
   cross-cutting/solution layer lives in one place (GDS Way, GOV.UK developer docs, KEP, Log4brains, Structurizr
   catalog). One home matters mechanically: CODEOWNERS works only inside one repository.
5. **What keeps it current is a mix of owners, time triggers and event triggers; nothing checks intent itself.**
   Freshness dates (Google, GOV.UK, hve-core) make lapses visible but don't prevent them. Event triggers (KEP
   milestones, GitLab definition of done, pre-launch design-doc review) and revisioned trace links (OpenFastTrace)
   tie updates to change. Fitness functions catch structural drift only.
6. **For coding agents, vendors and studies converge: instruction files are context, not enforcement, and should
   carry only what the repository cannot show.** Architecture overviews are redundant and add cost (Gloaguen et al.
   2026); mission, non-goals, cross-repo boundaries and decisions "made in a meeting" are exactly what the repo can't
   show. Only Spec Kit defines a binding intent document (a versioned "constitution" checked by gates). No tool
   defines a cross-repository intent layer.
7. **Leave out:** implementation detail and technology names, plans/roadmaps, restated content owned elsewhere
   (including the parent's rules), anything a linter or the repo already expresses, and aspirational text presented
   as commitment.

Section 10 turns this into a structure proposal (INFERENCE).

## 2. Method and source status

Five tracks (notes 01–05): a workflow broad sweep with 3-vote adversarial verification
(23 of 25 claims confirmed, 2 refuted), then four targeted tracks reading primary texts in full.

Unreachable or degraded, and what was used instead:
- **TOGAF 9/9.1/10** (all pubs.opengroup.org pages redirect to a sign-in; Wayback blocked): UNREACHABLE. The free
  TOGAF 7 text (2001) was used. Whether later versions changed the principle hierarchy is unverified.
- **iso.org Directives** (Cloudflare 403): the ISO/IEC Directives Part 2, ed. 9.0 (2021-05) full text hosted by CTA was used.
- **Cursor rules docs** redirect to Grok Build docs; the Cursor-branded page is UNREACHABLE.
- **Building Evolutionary Architectures** (paywalled), **GitLab handbook frontmatter page** (403): UNREACHABLE.
- Copilot docs, Böckeler (martinfowler.com 2025) and HumanLayer quotes came through a summarising fetch and may be
  lightly paraphrased.
- Refuted in verification, not used: "the Rust RFC template makes Motivation the primary orienting element";
  "purpose provisions escape the specific-over-general canon".

## 3. Q1 — Practices that place intent above decisions and specs

### 3.1 Software

**arc42** (docs.arc42.org, live 2026; Starke, INNOQ 2022-08-04; template authors' general advice).
Four layers: §1 Introduction and Goals (requirements summary, top 3–5 quality goals, stakeholders) → §2 Constraints
(including organisation-wide ones) → §4 Solution Strategy ("cornerstones … the basis for many other detailed
decisions", each motivated from goals and constraints) → §9 ADRs. Detail is pushed down: "Defer detailed and complete
quality requirements to arc42 section 10!" A goal→strategy table (Tip 1-17, §4) links each top goal to its approach.
*Orient/bind:* goals orient, constraints bind, strategy justifies. *Gaps:* §1 is requirements, not mission; no
non-goals field. *Fit:* per system; a solution spanning repos needs one solution-level instance plus per-repo ones.

**Kubernetes KEP** (kubernetes/enhancements template, master; project process rules, first-hand).
Summary → Motivation → Goals ("How will we know that this has succeeded?") → Non-Goals ("help to focus discussion")
→ Proposal → Design Details. Intent is approved before design: merged Summary+Motivation signals "SIG acceptance";
merged Proposal signals "agreement on a proposed design". *Fit:* per change, not standing; the goals/non-goals
pattern and "merge intent first" transfer directly to PR review.

**Google design docs** (Ubl, industrialempathy.com, 2020-07-06; first-hand insider account).
Context and scope ("isn't a requirements doc … objective background facts") → goals and non-goals → design.
Non-goals are "things that could reasonably be goals, but are explicitly chosen not to be goals" — and "you might
still select a solution that provides it, if it doesn't introduce trade-offs". So a non-goal means *not required*,
not *forbidden*. Cross-cutting concerns are standardised by the organisation and referenced, not repeated.

**Python PEP 1** (peps.python.org, Active, last modified 2026-11-08; community governance).
Motivation (why the status quo is inadequate) and Rationale (why this design, alternatives) are separate. Force is
typed: Informational PEPs — "users and implementers are free to ignore"; Process PEPs — "users are typically not free
to ignore them". Accepted PEPs become "historical"; Active meta-PEPs stay living. *Fit:* precedent for a typed force
header and for two lifecycles in one series (INFERENCE).

**Amazon Working Backwards / PR-FAQ** (Vogels, allthingsdistributed.com, 2006-11-01; first-hand).
The press release ("what the product does and why it exists", from the customer's view) is written first, then
documents "closer to the implementation". Order in time only; no maintenance mechanism stated.

**TOGAF Architecture Vision and Principles** (TOGAF 7, 2001, free text; TOGAF 9/10 UNREACHABLE).
Phase A defines vision, in/out of scope and constraints "informed by a set of architectural principles", adopted by
the sponsor "signing the Statement of Architecture Work". Principles: Name / Statement / Rationale / Implications,
"clearly related back to the business objectives", no technology platforms in name or statement, 10–20 in total,
an amendment process after ratification.

**Product Vision Board** (Pichler, 2011, updated 2025-10-13; consultant, partly first-hand).
Vision on top; target group, needs, product (≤5 features), business goals as the strategy beneath. "Your product
vision should not be a plan"; keeping vision and strategy separate "enables to change your strategy while staying
grounded in your vision". The vision is "a first filter for new ideas" — orienting force.

**C4 System Landscape / Context** (c4model.com, undated; general method). Descriptive only, no normative force.
Shows systems "you don't have responsibility or ownership of" — the natural place to draw the parent platform.

**Harmel-Law, "Scaling the Practice of Architecture, Conversationally"** (martinfowler.com, 2021-11/12; first-hand).
Team-sourced 8–15 S.M.A.R.T. principles, each adopted via ADR; ADRs must flag "the principles which apply, but also
when their decision conflicts"; overriding a principle needs a "strongly justified" ADR, changing one a superseding
ADR. Strategy and cross-functional requirements sit outside governance as context. *Fit:* closest match found to a
team that already governs by ADR (INFERENCE).

**Diátaxis "explanation"** (diataxis.fr, undated). Explanation "doesn't have direct implications for what they do";
"you're not giving instruction". Supports keeping orienting text visibly apart from binding text.

**Nygard ADR (2011) and MADR 4 (2024-09-17).** Neither has a field naming the intent or principle a decision
serves; the upward link is implicit in Context/Decision Drivers. MADR's optional "Confirmation" links a decision to
its fitness function.

**Rust RFC template** (master 2026). "Future possibilities" is explicitly not a reason to accept an RFC — a marker
that keeps aspirational text from reading as commitment.

### 3.2 Beyond software

**Military commander's intent** (US Army ADP 6-0 *Command and Control*, 07 July 2026, supersedes the 2019
*Mission Command* edition; ADP 5-0, 2019; USMC MCDP 1, 1997 text; official doctrine, read in full).
Intent = purpose + key tasks + end state; "Commanders convey their intent in a format they determine most suitable".
Key tasks "are not specified tasks for any subordinate unit". Tiers with different force: intent (end state) →
concept of operations ("the way or sequence of actions") → tasks → control measures ("plans and orders, laws and
regulations, and unit standard operating procedures"; graphic ones "always prescriptive"). Subordinates follow the
plan "until they realize that their orders and the plan are no longer suitable", then act "within their commander's
intent". MCDP 1: "the intent is predominant … the intent is more lasting and continues to guide our actions"; simplest
form "… in order to …". INFERENCE: intent licenses departure from the *plan*, never from *constraints* — no single
sentence says this. *Disagreement:* Rolls (Canadian Army Journal, Feb 2025; read only via a summarising fetch) argues a
separate intent paragraph is unnecessary and purpose should ride on each task; he cites a study where only 34% of
subordinate responses matched the commander's intent. The Cox rebuttal was not read.

**Legislative purpose clauses and overviews** (NZ LDAC *Legislation Guidelines* 2021; UK OPC *Drafting Guidance*
2024-03-19; UK Cabinet Office *Guide to Making Legislation* 2025-09; official general advice, read in full).
NZ: the objective is the bill's "backbone"; "Each provision should relate to a policy objective" (2.2); a purpose
should "guide interpretation … when there is uncertainty, and act as a test for decision making". UK three tiers:
overview ("not usually intended to have any operative effect … merely as a signpost") vs purpose clause ("intended to
affect the interpretation of other provisions") vs operative rules (OPC 3.2). Non-operative text inside a binding
instrument is "likely to go wrong because the courts will be inclined to attribute legal effect to them" — put it in
explanatory notes or guidance instead (Guide 9.5; NZ 2.3 makes the same point). Preambles: *Jacobson v. Massachusetts*
(1905) — never "the source of any substantive power"; but the French Conseil constitutionnel (71-44 DC, 1971) enforced
a principle from the preamble. Scholarly split: Stack (2019, enacted purposes limit readings) vs Scalia & Garner
(2012, prefatory text "does not limit or expand" operative clauses).

**ISO/IEC Directives Part 2** (ed. 9.0, 2021-05; authoritative drafting rules). Informative elements may not carry
requirements; the Introduction is informative and holds the reasons for the document and for any preference among
alternatives. The Scope is mandatory and normative but holds "no requirements, permissions or recommendations", is
"worded as a series of statements of fact", and should name subjects "reasonably inferred to be covered but actually
excluded" — a formal analogue of non-goals (INFERENCE). Note: in ISO "normative" ≠ mandatory.

**EU Treaties** (TEU Art. 5; TFEU Arts. 2, 193, 288; legislation.gov.uk copy, unchanged since Lisbon). Conferral
(competences not conferred "remain with the Member States"), subsidiarity, proportionality ("shall not exceed what is
necessary"). Instruments carry their force in their type: regulation binding in its entirety; directive binding "as to
the result … but shall leave to the national authorities the choice of form and methods"; recommendations "no binding
force". Art. 193: Member States may keep "more stringent" measures, compatible and notified.

**Clinical guidelines — AGREE II** (2009, update 2017; appraisal standard, read in full). Domain 1 "Scope and Purpose"
(objective, questions, population) explicitly scores exclusions ("The explicit exclusion of some populations …"); the
rationale may sit in a separate document. Recommendations are held to a different standard: "specific and unambiguous",
uncertainty stated.

## 4. Q2 — The solution's intent and the parent organisation's frame

What the sources say is **taken over by reference**:
- **TOGAF 7:** enterprise → IT → architecture principles; lower levels are "informed by, and elaborate on" higher
  ones; nothing allows relaxing a higher principle. Example #1 applies principles "to all organizations within the
  enterprise".
- **arc42:** organisation-wide constraints go into §2 ("Consider the constraints of other systems within the
  organization", "Document organizational constraints"); a stakeholder table maintained elsewhere is only
  cross-referenced (tip 1-22); unreasonable constraints are negotiated (tip 2-2), not silently ignored.
- **Structurizr system catalog:** one shared file of system-level definitions only; each workspace `extends` it by URL
  and adds internals. The closest technical analogue of "inherit by reference, add locally".
- **Google Cloud control taxonomy** (Evans, 2025-08-15; vendor advice): golden paths (steer), guardrails ("hard,
  non-negotiable backstops"), safety nets (react), manual checkpoints (human review). "Tenants are the 'why' behind
  the platform controls."
- **Pichler:** reuse the company vision, or make sure the two "aren't in conflict".
- **Team Topologies** (Skelton & Pais, 2019 transcript): the parent platform is X-as-a-Service; its ground rules can be
  as thin as a page of "we only use these services … here's the way we use them".

What the solution **may add or narrow**:
- Its own narrower principles (TOGAF "elaborate"; Harmel-Law team-sourced principles).
- Leaving a golden path, with a recorded reason. Positions differ: Google 2023 "Be optional"; Spotify 2020 (first-hand)
  "We try to steer everybody"; guardrails are never optional.
- Its own non-goals and scope exclusions (KEP, ISO Scope, Ubl).
- Military: each intent "nests within the commander's intent two levels up" and "does not restate the 'why'" but
  states the unit's purpose "in relationship to the higher commander's intent"; commanders "tailor their use of control
  measures to conform to the higher echelon commander's intent"; freedom by default — "full freedom of action … unless
  the order … includes constraints"; and the parent should "impose minimum constraints" (ADP 6-0 1-64, 1-66, 3-51,
  3-52, 3-54).
- EU: residual competence stays below (TEU 5(2)); the lower level may tighten, compatibly and with notice, never loosen
  (TFEU 193); directives fix the result and leave method to the lower level (TFEU 288).
- Legislation: secondary legislation stays within the purposes and scope the parent Act set, and keeps its definitions
  (NZ 14.3). Incorporation by reference carries four named risks — quality, accessibility, legitimacy (changes flow in
  automatically, outside the referring body's control) and process (NZ 15.3). This is the closest source on *how* to
  reference the parent: state whether the reference floats with the parent or is pinned (INFERENCE).

INFERENCE: classify every inherited item as *guardrail* (cite, never restate, never relax), *golden path* (default;
deviation by ADR with reason) or *checkpoint* (the parent's review gate the solution must pass). Only the NZ guidelines
address how to reference parent material (§4 above); no software source does.

## 5. Q3 — Where the big picture lives across repositories, and what stops drift

**Placement converges on "split by scope":**
- Next to code: Google g3doc ("canonical locations within the source tree", SWE at Google ch. 10, 2020, first-hand);
  Backstage TechDocs (`dir:.` "in almost all situations"); Thoughtworks Radar (ADRs in source control).
- Central for cross-cutting: GDS Way ("larger-scale decisions in a central documentation repository", reviewed
  2026-03-05, first-hand); Log4brains (multi-repo: "all the ADRs have to be stored in a central repository" for now);
  KEP (intent in kubernetes/enhancements, code in k/k, user docs in kubernetes/website).
- **GOV.UK developer docs** (first-hand, closest match): one central repo holds cross-cutting pages and `repos.yml`
  (135 repos, each with an owning team); the site pulls each repo's `docs/` on merge and "on an hourly schedule, to pick
  up changes to docs included from other repos".
- **Structurizr** (vendor docs, v2026): per-repo `workspace.dsl` published to a server; a central umbrella repo "can
  work for smaller organisations" but "rapidly breaks down at scale", and collective ownership "may lead to the
  software architecture model becoming outdated or discarded". A landscape is generated by merging workspaces.
- **Backstage:** System ("collection of resources and components that exposes one or several public APIs") and
  Domain entities sit above components; `techdocs-entity` lets components reuse the System's docs. A multi-domain
  platform may map to a Domain or several Systems rather than one System (INFERENCE).

**Anti-drift mechanisms and what each catches:**

| Mechanism | Catches | Doesn't catch | Evidence |
|---|---|---|---|
| Scheduled aggregation (GOV.UK hourly pull) | stale *published* copies | stale text | first-hand |
| Build-time cross-repo xrefs (Antora; MkDocs + submodules) | broken cross-repo links | changed meaning | docs only |
| Link checker with fragments (lychee) | broken links/anchors | changed meaning; no first-hand cross-repo report found | docs only |
| Structurizr `inspect` (exit code = violations) | systems without docs or decisions, orphans | prose intent | docs only |
| Fitness functions / ArchUnit / MADR Confirmation | structural rule violations | mission, non-goals | Radar 2017/2018; 2026 Radar pairs with LLM review |
| Revisioned trace links (OpenFastTrace) | citations of a changed intent item | uncited intent | docs only |

Thoughtworks Radar vol. 34 (Apr 2026, first-hand): "Increased use of AI coding agents can accelerate drift from the
intended codebase and architecture designs … agents and humans replicate existing patterns, including degraded ones."

## 6. Q4 — Keeping intent documents current

**Ownership.** "Documents without owners become stale" (SWE at Google ch. 10; ~90% of the ownerless GooWiki pages had
no views or updates in months). GitHub CODEOWNERS requests owners automatically and can be required by branch
protection, but only within one repository. GitLab's handbook (first-hand) makes most page reviews optional (`^`) and
requires approval only for listed pages — tiered ownership.

**Time-based triggers** (first-hand, in real use): Google freshness metadata with email reminders after ~3 months
("Last reviewed by" bylines raised adoption); GOV.UK `last_reviewed_on` + `review_in` + `owner_slack` frontmatter and a
weekly central bot reading each site's `pages.json`; microsoft/hve-core `ms.date` with a 90-day CI gate on changed
files and a weekly scan that opens deduplicated issues (page updated 2026-11-06). Caveat observed: the GDS Way ADR page
was three months past its own review date on the day fetched — dates expose lapses, they don't prevent them.

**Event-based triggers** (first-hand): KEP — changes once `implementable` need every approver; the release checklist
"should be reviewed and updated every time this enhancement is being considered for a milestone" across three repos.
GitLab — docs are part of the definition of done. Google — review the design doc before launch so the "stated goals
… remain the stated goals". Agent-file guidance adds: update on repeated agent mistakes, architecture changes and model
releases (Anthropic, Kiro, Cursor).

**Links from lower artifacts to intent.** Free text in MADR/Nygard; adr-tools writes bidirectional links but only
within one log; Harmel-Law makes ADRs name the principles they apply or conflict with; arc42's goal→strategy table;
OpenFastTrace: code/tests/docs cite `req~item~1`, and bumping the revision marks every citation "outdated" until
re-confirmed — the strongest mechanism found, and it fits numbered specs (multi-repo tracing not verified).

**Disagreement.** Time-based vs event-based: Spotify (2020, first-hand) — "what about stable, good quality documentation
that has no need to be updated?". No source argues for one alone; Google uses both.

Not found: a first-hand case where ADR acceptance is blocked until the solution intent is checked (closest: KEP
approver gate, MADR Confirmation).

## 7. Q5 — Writing intent for coding agents

**What vendors say (first-hand for their tools, all undated unless noted):**
- **Anthropic Claude Code:** "Claude treats CLAUDE.md files and auto memory as context. They aren't enforced
  configuration." "If something has to happen every time, make it a hook, a deny rule, or a managed setting." "Only write
  down what Claude can't find by reading the repo" — e.g. "A decision your team made in a meeting", misleading legacy
  patterns. Listed as old advice: "Describe your architecture and file layout in CLAUDE.md". Target <200 lines; files
  are concatenated (not overridden), so on conflict Claude "may follow either one". Revisit "after major model releases".
- **GitHub Spec Kit** (main, 2026-12-04): the only source with a *binding* intent document. A "constitution" of
  declarative, testable MUST principles with rationale; semver (MAJOR = principle removal/redefinition); Ratified/Last
  Amended dates; "Constitution supersedes all other practices"; a plan-template "Constitution Check" gate, violations
  justified in "Complexity Tracking". Specs: "Focus on WHAT users need and WHY / Avoid HOW"; `[NEEDS CLARIFICATION]`
  markers prevent "plausible but potentially incorrect assumptions". Runtime guidance lives in a separate file.
- **Kiro steering** (updated 2026-10-21): `product.md` (purpose, users, goals — "the 'why' behind technical decisions"),
  `tech.md`, `structure.md`; inclusion modes always / fileMatch / manual / auto; `#[[file:…]]` references instead of
  copies; "Explain why decisions were made"; workspace beats global steering; team steering via MDM or a central repo.
- **AGENTS.md / Codex:** nearest file wins; Codex concatenates root→cwd with a 32 KiB default cap.
- **Copilot:** repo, path-specific and org instructions; org instructions apply only on GitHub.com surfaces and rank
  lowest in Chat; "short, self-contained statements", "must not be task specific"; references to external resources
  may not work well.
- **Cursor** (via redirect target): team rules take precedence over project and user rules; "Reference files instead
  of copying their contents".

**What studies found (arXiv, all read; existence and dates spot-checked):**
- Gloaguen et al. 2602.11988 (Feb 2026): context files give no significant success gain and +20% cost; instructions
  *are* followed; "Context files are not effective at providing a repository overview"; they help only when other docs
  are removed — "mostly redundant with existing documentation".
- Khatri 2607.27250 (Jul 2026): correctness unchanged; agents fail on skill, not missing knowledge.
- Lulla et al. 2601.20404 (Jan 2026): runtime −29%, output tokens −17% on one agent; correctness not measured.
- McMillan 2605.10039 (May 2026): no adherence effect of size between 25 and 500 lines; compliance decays within a session.
- Chatlatanagulchai et al. 2511.12884 (Nov 2025): 68% of 2,303 files carry architecture; files grow by additions.
- Shanto et al. 2611.02383 (Nov 2026): 40% of files touched once; 16% of parallel-format sections diverge.
- No study tests mission, design-intent or non-goal content specifically.

**Practitioner reports (anecdotal):** Böckeler (martinfowler.com, 2025-10-15) saw agents both under-follow and
"go way overboard because it was too eagerly following instructions". HumanLayer (2025-11-25): "Prefer pointers to
copies"; "Never send an LLM to do a linter's job".

**Hierarchy across tools disagrees:** Cursor team-first; Kiro workspace-first; Copilot Chat personal-first, org last;
Claude concatenates with no override. INFERENCE: a shared intent layer should be written so it cannot conflict with
repo files, rather than rely on precedence.

## 8. Q6 — What to leave out

| Exclusion | Who says it |
|---|---|
| Implementation detail: schemas, APIs, code, pseudo-code, technology names in principles | Ubl; TOGAF 7; C4; Spec Kit ("Avoid HOW") |
| Plans, roadmaps, money targets in the vision | Pichler; arc42 (business goals belong in the project contract) |
| Restated content owned elsewhere (requirements, stakeholders, parent rules, cross-cutting docs) | arc42 tips 1-22/2-4; Ubl; Kiro `#[[file:]]`; Cursor; HumanLayer |
| Anything the repo or existing docs already show, including architecture/file layout | Anthropic; Gloaguen (empirical); agents.md |
| Rules a linter/CI/hook can enforce | Codex; Cursor; HumanLayer; Anthropic (hooks/deny rules) |
| Practices and platitudes posing as principles ("Keep it simple", TDD) | Harmel-Law; TOGAF 7 ("fluff", "motherhood") |
| Negated goals posing as non-goals ("shouldn't crash") | Ubl |
| Aspirational text presented as commitment | Rust RFC ("Future possibilities"); ISO (Introduction holds no requirements) |
| Task-specific or rare edge cases | Copilot; Cursor; Anthropic (move to skills/path rules) |
| More than the top few goals/principles | arc42 (3–5); Harmel-Law (8–15); TOGAF (10–20); Pichler (≤5 features) |
| Secrets; ALL-CAPS emphasis | Kiro; Anthropic |

From outside software (track 3): the "how" and method (ADP 6-0 1-71/1-73: "That is the province of the
subordinate"); standing rules and SOPs ("never repeats items that are part of the standard operating procedures");
the parent's "why" restated (ADP 6-0 1-66); laundry lists of tasks; political or emphatic non-operative text inside
the binding instrument (UK Guide 9.5, NZ 2.3); overviews that merely repeat headings (OPC 3.2.4); length ("The more
concise the commander's intent, the easier it is to understand and recall").

## 9. Comparison table

Fit ratings are INFERENCE for markdown-in-git across several repositories.

| Practice | Date | Type | Orients | Binds | Non-goals | Currency mechanism | Fit |
|---|---|---|---|---|---|---|---|
| arc42 §1/2/4/9 | live 2026; INNOQ 2022 | template authors' advice | §1 goals | §2 constraints | none | goal→strategy table | high per system; needs a solution instance |
| KEP | master | project process (FH) | Motivation, Goals | approved Proposal | explicit | intent merged first; milestone checklist | high for changes, not standing |
| Google design docs | 2020 | insider (FH) | context, goals | review consensus | explicit, "not required" | review before launch | medium; per design |
| PEP 1 | 2000/2026 | governance (FH) | Informational | Process PEPs | n/a | Active vs historical | high as force/lifecycle labels |
| Amazon PR/FAQ | 2006 | first-hand | press release | — | none | none | medium; user-view mission |
| TOGAF vision + principles | v7 2001 (9/10 unreachable) | standard | vision | principles (declared) | scope out | amendment process | medium; template useful, method heavy |
| Product Vision Board | 2011/2025 | consultant | vision | — | ≤5 features | strategy changes, vision stable | medium; translate for internal platform |
| C4 landscape/context | undated | method | diagram | — | — | — | high for "how parts fit" |
| Harmel-Law principles + ADRs | 2021 | first-hand | strategy, CFRs as context | principles via ADR | — | superseding ADR; ADRs flag conflicts | high; matches ADR culture |
| ISO Directives Pt 2 | ed. 9, 2021 | drafting rules | Introduction (informative) | provisions | Scope exclusions | — | high as labelling convention |
| Spec Kit constitution | 2026 | vendor method | spec WHAT/WHY | MUST principles + gates | — | semver, ratified/amended | high for agent-read binding layer |
| Kiro / CLAUDE.md / AGENTS.md | 2025–2026 | vendor docs | product.md, context files | none (hooks/CI bind) | — | review in PRs; model releases | high for distribution; no cross-repo layer |
| Structurizr catalog + workspaces | v2026 | vendor advice | landscape | catalog by reference | — | push in CI; inspect | high for model; not prose |
| Backstage System/Domain + TechDocs | undated | framework docs | System docs | — | — | per-repo CI publish | medium |
| GOV.UK dev docs + review dates | 2026 | first-hand | central pages | — | — | hourly pull; review_in + bot | high; closest real setup |
| hve-core freshness | 2026-11 | first-hand | — | — | — | ms.date 90-day CI gate | high; copyable |
| OpenFastTrace | current | tool docs | — | trace links | — | revision bump → outdated | high for numbered specs; multi-repo unverified |


| Practice (beyond software) | Date | Type | Orients | Binds | Non-goals | Currency mechanism | Fit (INFERENCE) |
|---|---|---|---|---|---|---|---|
| Commander's intent (ADP 6-0, MCDP 1) | 2026 / 1997 | official doctrine | intent: purpose, key tasks, end state | control measures, laws, SOPs | — | re-issued with each order | high as model for nesting and deviation |
| Legislative purpose/overview (NZ, UK) | 2021 / 2024 / 2025 | official drafting advice | overview (signpost) | purpose clause (interpretive), operative text | — | "consider whether the overview also requires amendment" | high for force labelling |
| EU conferral/subsidiarity | Lisbon text | treaty | objectives | regulation / directive (result) | residual competence | — | high for tighten-not-loosen rule |
| AGREE II scope and purpose | 2009/2017 | appraisal standard | scope and purpose | recommendations | scored exclusions | — | medium; useful checklist |

## 10. A structure for this team's intent layer (INFERENCE)

Derived from the evidence above; not taken from any one source.

1. **One home.** Put the solution-level intent in one repository (the docs-site repo or the platform repo), under
   required CODEOWNERS. Other repos link to it; they don't copy it (Structurizr catalog, GOV.UK, CODEOWNERS limits).
2. **Two documents, two forces, labelled in frontmatter** (PEP 1 types, ISO informative/normative, Spec Kit):
   - *Solution intent* (`force: orienting`): mission in a few sentences from the domains' view (PR/FAQ, Pichler);
     design intention; non-goals defined as "plausible goals deliberately not pursued — not prohibitions" (Ubl);
     scope exclusions as statements of fact (ISO Scope); a landscape of repos, apps and the parent platform as
     not-owned systems (C4), each repo's role in one line.
   - *Solution principles* (`force: binding`): 8–15 testable statements with rationale and implications
     (TOGAF template, Harmel-Law), adopted by ADR like the target pictures; changed only by a superseding ADR;
     semver and ratified/amended dates (Spec Kit).
3. **Parent frame by reference.** A short section listing the parent's rules by link and class — guardrail /
   golden path / checkpoint — with the rule that the solution may narrow, never relax, and that deviation from a
   golden path needs an ADR (TOGAF 7, arc42, Google Cloud taxonomy, TFEU 193). State whether each link floats with
   the parent's current version or is pinned (NZ 15.3). Add a default-freedom line: what the parent and the binding
   guidance don't constrain is a design choice for the repo, not a violation (ADP 6-0 3-52, TEU 5(2)).
4. **Upward links.** Add an "Serves / Conflicts with" field to the ADR template naming principle or intent IDs
   (Harmel-Law); give principles stable IDs so specs and ADRs can cite them; optionally revision-tag them so a change
   flags citing documents (OpenFastTrace).
5. **Currency.** Owner and `last_reviewed` + `review_in` frontmatter checked by CI (hve-core, GOV.UK) *plus* event
   triggers: a PR-template line "does this change intent, boundaries or a principle?" in every repo, and a review of
   the intent at each ADR that adopts or supersedes a target picture (KEP, Google pre-launch review).
6. **Agent entry points.** Each repo's AGENTS.md/CLAUDE.md stays short: this repo's role, a pointer to the intent and
   principles, which doc type wins on conflict, and only facts the repo cannot show. Generate or symlink tool-specific
   files from one source (Shanto: 16% divergence). Rules that must always hold go into CI or hooks, not prose
   (Anthropic, Spec Kit gates).
7. **Deviation rule for agents.** When a spec or target picture doesn't fit, an agent may propose departing from the
   plan if that serves the stated purpose, never from a binding constraint, and must surface the deviation (ADP 6-0
   1-77/1-81; Harmel-Law's justified-override ADR).
8. **Leave out** everything in §8, and above all: repo-discoverable architecture, the parent's rules restated, and plans.

## 11. Disagreements (both positions)

1. **Does stated intent bind?** Binding when enacted/adopted: Stack (2019), TOGAF "Primacy of Principles", Spec Kit
   ("supersedes all other practices"). Orienting only: Scalia & Garner / Heller (prefatory clause "does not limit"),
   Pichler (filter), Harmel-Law (principles may be overridden with justification), all agent vendors (context, not
   enforcement).
2. **Docs next to code vs central.** Next to code: Google, TechDocs, Radar. Central: GDS Way, Log4brains, GOV.UK, KEP.
   The sources split by scope rather than truly conflicting (INFERENCE).
3. **Time vs event review.** Time: Google, GOV.UK, hve-core. Against time alone: Spotify. Event: KEP, GitLab, Google
   design docs.
4. **Architecture overview for agents.** Include: Claude memory docs, Copilot, agents.md, Kiro `structure.md`; 68% of
   real files do. Leave out: Claude best practices ("old advice"), Gloaguen (empirically unhelpful).
5. **File length for agents.** <200 lines (Anthropic), <300 (HumanLayer), ≤2 pages (Copilot), <500 (Cursor), 32 KiB
   (Codex) vs no adherence effect 25–500 lines (McMillan).
6. **Effect of context files on cost.** +20% (Gloaguen) vs −29% runtime (Lulla).
7. **Golden paths.** Optional (Google 2023) vs steered (Spotify 2020).
8. **Non-goals.** "Not required, may still be met" (Ubl) vs "out of scope / do not build" readings (KEP-style).
9. **Who writes principles.** Top-down (TOGAF) vs team-sourced (Harmel-Law).
10. **Living vs snapshot.** Living until shipped (Ubl), Active meta docs (PEP 1) vs historical/superseded (PEP 1
    accepted, Nygard, Log4brains).

11. **Explicit intent paragraph or purpose per task.** Doctrine (ADP 6-0/5-0): explicit intent written personally.
    Rolls (2025): drop the paragraph, attach purpose to each task. Both: purpose first, two levels up, no method.
12. **Preambles.** Not a source of power (*Jacobson* 1905) vs enforced (Conseil constitutionnel 71-44 DC, 1971).

## 12. Open gaps

- No study of mission, design-intent or non-goal content in agent files; studies measure single-repo task success.
- No source specifies a cross-repository intent file for agents, or how an agent resolves a conflict between a shared
  intent doc and a repo file.
- No source specifies how a child document cites parent rules (link, pinned version, copy).
- No first-hand case of ADR acceptance gated on an intent check; no first-hand cross-repo link-check use.
- No evidence that freshness dates improve accuracy.
- Current TOGAF text UNREACHABLE; only TOGAF 7 verified.
- NZ LDAC page on purpose provisions (lac.org.nz outside allowed network; ldac.org.nz 403), Australian OPC manual,
  Canada *Legistics*, FM 5-0/6-0, ADP 6-0 (2019), MCDP 1 Change 1 (2018), Cox rebuttal (CAJ): UNREACHABLE or not read.

## 13. Sources

See the per-track notes for full quotes and access details. Primary sources used in this report:

- arc42: https://docs.arc42.org/section-1 , /section-2/ , /section-4/ , /section-9/ , tips 1-1, 1-22, 2-2, 2-4; Starke 2022 https://www.innoq.com/en/blog/brief-introduction-to-arc42/
- KEP template: https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/NNNN-kep-template/README.md
- Rust RFC template: https://raw.githubusercontent.com/rust-lang/rfcs/master/0000-template.md
- PEP 1: https://peps.python.org/pep-0001/
- Ubl 2020: https://www.industrialempathy.com/posts/design-docs-at-google/
- Vogels 2006: https://www.allthingsdistributed.com/2006/11/working_backwards.html
- TOGAF 7: https://www.opengroup.org/architecture/togaf7-doc/arch/p4/princ/princ.htm , https://www.opengroup.org/architecture/togaf7-doc/arch/p2/p2_initi.htm
- Pichler: https://www.romanpichler.com/blog/the-product-vision-board/ , https://www.romanpichler.com/blog/tips-for-writing-compelling-product-vision/
- C4: https://c4model.com/diagrams/system-landscape , https://c4model.com/diagrams/system-context
- Harmel-Law 2021: https://martinfowler.com/articles/scaling-architecture-conversationally.html
- Diátaxis: https://diataxis.fr/explanation/
- Nygard 2011: https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions ; MADR: https://raw.githubusercontent.com/adr/madr/main/template/adr-template.md
- ISO/IEC Directives Part 2 ed. 9.0 (2021): https://www.cta.tech/media/1ebl2xah/iso-iec-directives-part-2.pdf
- Stack 2019: https://ilr.law.uiowa.edu/sites/ilr.law.uiowa.edu/files/2023-02/Stack.pdf
- Google Cloud 2025: https://cloud.google.com/blog/products/application-modernization/platform-engineering-control-mechanisms ; 2023: https://cloud.google.com/blog/products/application-development/golden-paths-for-engineering-execution-consistency
- Spotify golden paths 2020: https://engineering.atspotify.com/2020/08/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem
- Team Topologies: https://teamtopologies.com/key-concepts , https://teamtopologies.com/key-concepts-content/what-is-a-thinnest-viable-platform-tvp
- Structurizr: https://docs.structurizr.com/workspaces/enterprise , /generate , /inspect
- Backstage: https://backstage.io/docs/features/software-catalog/system-model ; TechDocs docs on raw.githubusercontent.com/backstage/backstage/master/docs/features/techdocs/
- GOV.UK: https://raw.githubusercontent.com/alphagov/govuk-developer-docs/main/README.md ; https://alphagov.github.io/tech-docs-gem/configure_project/page_expiry_and_review/index.html ; https://raw.githubusercontent.com/alphagov/tech-docs-monitor/main/README.md
- GDS Way: https://gds-way.digital.cabinet-office.gov.uk/standards/architecture-decisions.html
- Log4brains: https://raw.githubusercontent.com/thomvaill/log4brains/master/README.md
- SWE at Google ch. 10: https://abseil.io/resources/swe-book/html/ch10.html
- hve-core: https://microsoft.github.io/hve-core/docs/contributing/documentation-maintenance
- GitLab docs workflow: https://gitlab.com/gitlab-org/gitlab/-/raw/master/doc/development/documentation/workflow.md ; handbook CODEOWNERS: https://gitlab.com/gitlab-com/content-sites/handbook/-/raw/main/.gitlab/CODEOWNERS
- Thoughtworks Radar vol. 34 (2026-04): https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/04/tr_technology_radar_vol_34_en.pdf
- OpenFastTrace: https://raw.githubusercontent.com/itsallcode/openfasttrace/main/README.md
- Spec Kit: https://raw.githubusercontent.com/github/spec-kit/main/spec-driven.md , .../templates/constitution-template.md , .../templates/commands/constitution.md , .../templates/plan-template.md
- Kiro: https://kiro.dev/docs/steering/
- AGENTS.md: https://agents.md ; Codex: https://learn.chatgpt.com/docs/agent-configuration/agents-md
- Anthropic: https://code.claude.com/docs/en/memory , https://code.claude.com/docs/en/best-practices , https://code.claude.com/docs/en/large-codebases
- Copilot: https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions
- arXiv: 2602.11988, 2607.27250, 2601.20404, 2605.10039, 2511.12884, 2611.02383
- ADP 6-0 (2026): https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN47032-ADP_6-0-000-WEB-1.pdf ; ADP 5-0 (2019): https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN18126-ADP_5-0-000-WEB-3.pdf ; MCDP 1: https://ClausewitzStudies.org/readings/mcdp1.pdf
- Rolls 2025 (summarising fetch only): https://www.canada.ca/en/army/services/canadian-army-journal/articles/2025/short-bursts-rolls-commanders-intent-redux.html
- NZ LDAC Legislation Guidelines 2021: https://assets.ctfassets.net/6i3jqfgtuxyj/6aiZYGGoVQ4Kym4HcsdhaZ/0c429e6e0446174552aff55a36c073d9/LDAC-Legislation-Guidelines-2021-edition.pdf
- UK OPC Drafting Guidance 2024: https://www.gov.uk/government/publications/drafting-bills-for-parliament/2024-03-19-drafting-guidance ; Guide to Making Legislation 2025: https://assets.publishing.service.gov.uk/media/68c14f2b7596dbfa052bfde2/2025_Guide_to_Making_Legislation_-_September.pdf
- Jacobson v. Massachusetts: https://www.law.cornell.edu/supremecourt/text/197/11 ; Conseil constitutionnel 71-44 DC: https://www.conseil-constitutionnel.fr/decision/1971/7144DC.htm
- TEU Art. 5 / TFEU: https://www.legislation.gov.uk/eut/teu/article/5 , https://www.legislation.gov.uk/eut/teec/article/288 , /193 , /2
- AGREE II: https://www.agreetrust.org/wp-content/uploads/2017/12/AGREE-II-Users-Manual-and-23-item-Instrument-2009-Update-2017.pdf
- Böckeler 2025 (martinfowler.com, Understanding Spec-Driven Development); HumanLayer 2025 ("Writing a good CLAUDE.md") — anecdotal
