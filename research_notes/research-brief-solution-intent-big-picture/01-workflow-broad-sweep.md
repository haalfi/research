# Track 1: deep-research workflow run (broad sweep)

Run date: 2026-12-04. Workflow `deep-research`: 5 search angles, 23 sources fetched, 95 claims extracted, top 25 verified by 3 adversarial votes each (2 refutes kill). 23 confirmed, 2 refuted. 7 claims dropped by budget (not verified).

Angles: Software intent-above-decisions frameworks (primary docs), Non-software intent above rules, Inheriting the parent organisation's frame, Multi-repo big picture and drift prevention, Intent docs for coding agents (first-hand guidance)

## Synthesis summary (workflow output)

The verified evidence points to one pattern across fields: a short, separate intent layer comes before the binding material, and it is kept apart from that material. arc42 puts intro/goals (top 3-5 quality goals, stakeholders) first, then constraints, then a short solution strategy, then ADRs. KEP and design-doc templates put Motivation, Goals and Non-Goals before the Proposal and approve intent before design. Amazon writes the press release ('why it exists') before anything close to implementation. ISO drafting rules make the Introduction informative (no requirements) and the Scope normative but requirement-free, with explicit exclusions. In law, scholars disagree about whether a stated purpose only orients or actually binds. On Q2, arc42 handles what the parent organisation imposes as a separate Constraints section, and an ADR-adopted intent document that holds formal authority starts to limit lower rules (that last part is inference from Stack). For multi-repo upkeep (Q3/Q4), Structurizr recommends per-repo models published centrally, plus an optional shared catalog that holds system-level definitions only, rather than one central umbrella repo. Backstage's System/Domain entities give a solution-level anchor. Microsoft's hve-core shows one working CI freshness check: a review-date field, a 90-day threshold, a PR gate and a weekly scan that opens issues. Nothing on Q5 (writing intent for coding agents) or on military commander's intent, constitutions or TOGAF survived verification, so those parts of the brief are still unanswered.

## Verified findings

### F0 [high] vote 3-0 (5 claims)

arc42 has four layers, top to bottom. Section 1 (Introduction and Goals) is a short summary of requirements and driving forces, the top 3 (at most 5) quality goals ranked by stakeholder importance, and a stakeholder table. Section 2 holds Constraints. Section 4 (Solution Strategy) is a short set of 'cornerstone' decisions, each justified from the problem statement, the quality goals and the key constraints. Section 9 holds the individual architecture decisions (ADRs). Full quality requirements go down to Section 10, so the summary that orients stays apart from the detail.

Sources: https://docs.arc42.org/section-1, https://docs.arc42.org/section-4/, https://docs.arc42.org/section-9/, https://www.innoq.com/en/blog/brief-introduction-to-arc42/

Evidence: Merges claims 0, 1, 2, 9, 11 (all 3-0). Official docs (live in 2026, cite ISO 25010:2023): 'The top three (max five) quality goals...'; Tip 1-16 'Describe only the top 3-5 quality goals in the introduction!'; Tip 1-18 'Defer detailed and complete quality requirements to arc42 section 10!'; Section 4: 'These decisions form the cornerstones for your architecture. They are the basis for many other detailed decisions or implementation rules... Motivate what you have decided... based upon your problem statement, the quality goals and key constraints.' The INNOQ write-up is by co-creator Gernot Starke, 2022-08-04: 'You may have already captured the most important decisions of your architecture in the solution strategy... Use Architecture Decision Records.' Type: general advice from the template authors. Qualifications: arc42 frames Section 1 as requirements and driving forces, not as mission or vision. It has no non-goals field. It warns that architecture quality goals are not project goals. The tips are recommendations, not enforced caps. Fit (inference): good for one system's docs-as-code. It is per-system, so for a solution spread over several repos it would need a solution-level instance plus per-repo instances.

### F1 [high] vote 3-0

arc42 builds in a traceability link from goals to strategy (Q4). Tip 1-17 and the optional Section 4 table (Quality goal | Scenario | Solution approach | Link to Details) tie each top goal to the approach that serves it and to the detailed sections.

Sources: https://docs.arc42.org/section-1, https://docs.arc42.org/section-4/

Evidence: Claim 2 (3-0). Tip 1-17: 'Combine quality goals with the action points of the solutions strategy section!'. Section 4 offers the table 'Quality goal | Scenario | Solution approach | Link to Details' and says to 'Refer to details in the following sections'. The link runs from strategy down to sections 5/8. Section 9 points back to Section 4. Calling this 'traceability' is the researchers' framing. arc42 itself prescribes no lint or CI check for it.

### F2 [medium] vote 3-0

arc42 has a separate Constraints section for binding limits, and it explicitly includes limits set above the system (company-wide technology choices, government regulations). It is the clearest software example of taking over the parent organisation's frame by reference while keeping goals separate (Q2).

Sources: https://www.innoq.com/en/blog/brief-introduction-to-arc42/, https://docs.arc42.org/section-2/

Evidence: Claim 10 (3-0, verifier confidence medium). Official docs: 'These constraints sometimes go beyond individual systems and are valid for whole organizations and companies'; 'Architects should know exactly where they are free in their design decisions and where they must adhere to constraints'; Tip 2-1 'Consider the constraints of other systems within the organization'; Tip 2-3 'Document organizational constraints.' The supporting quote in the claim was a paraphrase, not verbatim. Inference caveats: arc42 never uses 'binds vs orients'. Its constraints also cover time, money and conventions, not only parent rules. It says constraints 'may be negotiable'. Section 1 goals also carry some binding weight. No verified source covered TOGAF enterprise vs segment principles, golden paths or subsidiarity.

### F3 [high] vote 3-0 (2 claims)

The Kubernetes KEP template puts Motivation, with explicit Goals and Non-Goals subsections, after the Summary and before the Proposal and Design Details. Goals are framed as success criteria ('How will we know that this has succeeded?'). Non-goals are stated to 'help to focus discussion and make progress.'

Sources: https://kubernetes.github.io/ingress-nginx/enhancements/YYYYMMDD-kep-template, https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/NNNN-kep-template/README.md

Evidence: Merges claims 3 and 4 (3-0). Quote: 'This section is for explicitly listing the motivation, goals and non-goals of this KEP. Describe why the change is important and the benefits to users.' A verifier checked the canonical upstream template on master: Motivation (l.176), Goals (187), Non-Goals (194), Proposal (201), Design Details (248). The cited page is ingress-nginx's undated derivative copy. Type: project governance template (first-hand process rules). Fit (inference): written for one change at a time, not for a standing solution-level document. The Goals/Non-Goals pattern carries over directly to markdown in git.

### F4 [high] vote 3-0

KEPs approve intent before design and record the two as separate milestones. A merged Summary+Motivation signals acceptance of the goals. A merged Proposal signals agreement on the design. Authors are told to 'merge early' with only the overview sections and fill in details through later PRs.

Sources: https://kubernetes.github.io/ingress-nginx/enhancements/YYYYMMDD-kep-template, https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/NNNN-kep-template/README.md

Evidence: Claim 5 (3-0). Upstream lines 802-803: 'the Summary and Motivation sections being merged, signaling SIG acceptance' / 'the Proposal section being merged, signaling agreement on a proposed design'; 'aim to get the goals of the KEP clarified and merged quickly.' The milestones are listed as examples ('might include'), not mandatory gates. Formal approval also uses kep.yaml status and production-readiness review. This is relevant to Q4: in a PR-reviewed workflow, intent can be its own reviewable, mergeable unit.

### F5 [medium] vote 3-0

The Rust RFC template explicitly marks 'Future possibilities' content as non-binding. Writing something there is no reason to accept an RFC, and justifying material must live in Motivation or Rationale. This is a documented way to keep aspirational text from being read as commitment (relevant to Q6, what to leave out of the binding parts).

Sources: https://raw.githubusercontent.com/rust-lang/rfcs/master/0000-template.md

Evidence: Claim 6 (3-0). Quote, verbatim on current master (2026-12-04): 'having something written down in the future-possibilities section is not a reason to accept the current or a future RFC; such notes should be in the section on motivation or rationale... The section merely provides additional information.' 'Non-binding' is the researchers' gloss. Single source. A related claim was refuted 1-2: that the Rust template makes Motivation 'the primary orienting element explicitly intended to guide the design, placed before any binding design detail'. Do not lean on that framing.

### F6 [medium] vote 3-0 (2 claims)

In Amazon's Working Backwards, the customer-facing launch documents (press release, then FAQ) are written first, and the work then moves toward documents closer to implementation. The press release is the explicit 'what it does and why it exists' statement, written from the customer's view.

Sources: https://www.allthingsdistributed.com/2006/11/working_backwards.html

Evidence: Merges claims 7 and 8 (3-0). Werner Vogels, 2006-11-01, first-hand: 'we start by writing the documents we'll need at launch (the press release and the faq) and then work towards documents that are closer to the implementation'; 'The press release describes in a simple way what the product does and why it exists... how the world will see the product - not just how we think about it internally.' Caveats: the post is about order in time and does not say the PR stays authoritative or is kept current. Secondary leads (Bryar & Carr 2021, not read in full) describe the PR/FAQ as a living document. Customers may be internal. Fit (inference): useful as a mission statement written from the user's view for an internal integration platform. It is product-launch oriented and has no maintenance mechanism.

### F7 [medium] vote 2-1 and 3-0

ISO/IEC drafting rules split every document into informative elements (they aid understanding or give context and background, and may not carry requirements) and normative elements (they set the scope or state provisions). The Introduction is informative, holds the reasons the document was prepared, and must hold the reasons for any stated preference among alternatives. Mapping this to orient vs bind is inference.

Sources: https://www.iso.org/sites/directives/current/part2/index.xhtml, https://www.cta.tech/media/1ebl2xah/iso-iec-directives-part-2.pdf

Evidence: Merges claims 12 (2-1) and 13 (3-0). iso.org was unreachable (403 Cloudflare challenge). Verified against a full-text copy of ISO/IEC Directives Part 2, ed. 9.0, 2021-05, hosted by CTA. 3.2.1/3.2.2 definitions are verbatim. 12.2: Foreword informative. 13.2: 'The Introduction is an informative element. It shall not contain requirements.' 13.5: 'the reasons for the preferences shall be explained in the Introduction.' 5.2: background 'can be given in the Introduction' (permissive). Split-vote caveat: in ISO, 'normative' means it defines scope or provisions, which include recommendations and statements. It does not mean mandatory, so normative ≠ binding. Type: authoritative drafting rules. Fit (inference): a strong model for labelling sections of an intent document as informative or normative so that coding agents can tell them apart.

### F8 [high] vote 3-0

The ISO Scope clause is mandatory and normative, yet it must contain no requirements, permissions or recommendations. It is worded as statements of fact and should, if necessary, name subjects a reader might reasonably assume are covered but are excluded. This is a formal analogue of explicit non-goals (the analogy is inference).

Sources: https://www.iso.org/sites/directives/current/part2/index.xhtml, https://www.cta.tech/media/1ebl2xah/iso-iec-directives-part-2.pdf

Evidence: Claim 14 (3-0). 14.1: 'the Scope should indicate subjects that might be reasonably inferred to be covered but actually excluded'; the example 'This document excludes ...'. 14.2: 'normative element because it delimits the subject... shall not contain requirements, permissions or recommendations'. 14.3: mandatory. 14.5: 'shall appear only once... worded as a series of statements of fact.' Checked via the 2021 ed. 9.0 copy because iso.org returned 403. ISO never uses the term 'non-goals'.

### F9 [medium] vote 3-0 (2 claims)

Legal practice shows a real disagreement about whether stated intent orients or binds. Stack (2019) argues that an enacted purpose provision, placed after the enacting clause, is part of the binding text and rules out readings that conflict with it. Unenacted 'whereas' preambles are only 'descriptive' aids for choosing among readings already allowed. Scalia & Garner's prefatory-materials canon (and Heller) treat both kinds only as indicators of meaning that do not limit operative clauses. Software analogue (inference): intent adopted with formal authority (e.g. by an ADR) acts as a limit on lower rules, while unadopted vision text only orients.

Sources: https://ilr.law.uiowa.edu/sites/ilr.law.uiowa.edu/files/2023-02/Stack.pdf

Evidence: Merges claims 15 and 16 (3-0). Kevin M. Stack, The Enacted Purposes Canon, 105 Iowa L. Rev. 283 (2019), peer-reviewed: 'the enactment of a statement of purpose changes the range of permitted meanings of a statute... exclude interpretations inconsistent with them, just as the adoption of a rationale for a rule excludes applications of the rule inconsistent with that rationale'; 'The prefatory-materials canon treats enacted purpose provisions no differently than unenacted preambles, bearing only on the choice among permissible interpretations.' The opposing position comes from Scalia & Garner, Reading Law 63 (2012), and Heller: a prefatory clause 'does not limit or expand the scope of the operative clause'. Yazoo (1889): the preamble 'cannot control the words of the act, unless they are doubtful or ambiguous'. Stack says the Court has never named his canon, and that purpose does not override text. A related claim was refuted 1-2: that purpose provisions are exempt from the specific-over-general canon and serve as a model of intent sitting above rules without competing with them.

### F10 [high] vote 3-0 (2 claims)

For architecture models spread over several repos, Structurizr recommends that each team keep its workspace.dsl next to its source code and publish it to a shared Structurizr server with `push` (optionally from the build pipeline after each commit). A central umbrella repo that !includes one fragment per system 'can work for smaller organisations' but 'rapidly breaks down at scale'. The reasons given are tooling limits, ordering and duplication, the fact that one failing fragment fails the whole build, limits on team features, and collective ownership that 'may lead to the software architecture model becoming outdated or discarded'. A central landscape view is generated with `pull` + `generate system-landscape`.

Sources: https://docs.structurizr.com/workspaces/enterprise

Evidence: Merges claims 17 and 18 (3-0). The page is official vendor documentation, undated, with sidebar binaries v2026.09.19: 'Rather than centralise all workspace.dsl files in a new git repo, somebody decides to install the Structurizr server, and asks each team to publish... This keeps all workspace.dsl files next to the source code in each team's git repo'; 'Collective ownership often results in a situation where nobody feels responsible or accountable for resolving issues.' Type: vendor general advice. It is one vendor and is about model files, not prose docs. Fit (inference): the trade-off it describes (one central place vs ownership next to the code) applies directly to where a solution-level intent document lives. For a small number of repos and teams, Structurizr itself says the central option can work.

### F11 [high] vote 3-0

To stop shared definitions drifting apart, Structurizr's recommended (optional) pattern is a 'system catalog'. It is one shared DSL file, published at a URL, that holds only system-level definitions (name, description, metadata, people) and no internals. Each team's workspace extends it by reference (`workspace extends <url>`) and adds internals with `!element`.

Sources: https://docs.structurizr.com/workspaces/enterprise

Evidence: Claim 19 (3-0): 'only the software system definitions should be included in this system catalog... The internal details (e.g. C4 containers and components) should be omitted... Creating a system catalog isn't required, but it does provide a way to enforce a consistent set of people and software systems across all workspaces.' Ownership of the catalog is left open. Fit (inference): this is the closest verified match to 'take over by reference, add locally' (Q2/Q3). A solution-level document holds only what is shared, and repo-level documents extend it rather than copy it.

### F12 [medium] vote 2-1

The Backstage catalog has entities above per-repo components. A System is 'a collection of resources and components that exposes one or several public APIs', hiding internals so owners can change the implementation. A Domain groups Systems. Either could anchor a solution's big picture in the catalog.

Sources: https://backstage.io/docs/features/software-catalog/system-model, https://raw.githubusercontent.com/backstage/backstage/master/docs/features/software-catalog/system-model.md

Evidence: Claim 20 (2-1). The definition is verbatim on master. Caveats: the docs never say 'solution' and do not tie components to repos. They say 'Typically, a system will consist of at most a handful of components', so a multi-domain integration platform might map to a Domain or to several Systems rather than one System (inference). The split vote reflects that the mapping to a 'solution level' goes beyond what the text says. No verified source covered keeping Backstage entities in sync with docs.

### F13 [medium] vote 3-0 (2 claims)

One first-hand, working freshness mechanism for docs-as-code is in microsoft/hve-core. Every docs/ file must carry an `ms.date` frontmatter field (enforced by lint), meaning last meaningful review or update. CI compares it with a 90-day threshold. The PR check covers changed files only and fails on stale ones. A weekly Monday 09:00 UTC scan covers all docs and opens deduplicated GitHub issues (one per file, with a hidden marker; repeats become comments), and the automation never closes those issues. Bumping the date acknowledges a review even when the content is unchanged.

Sources: https://microsoft.github.io/hve-core/docs/contributing/documentation-maintenance

Evidence: Merges claims 21 and 22 (3-0). Page last updated Nov 6, 2026: 'The freshness system compares this date against a configurable threshold (default: 90 days) and surfaces stale files through CI annotations, GitHub issues, and a weekly summary'; 'update ms.date to the current date to acknowledge the review. The date reflects the last review date, not necessarily the last time content changed'; 'Issues are not automatically closed.' Limits: files with a missing or malformed ms.date are skipped by the freshness script. ADRs use their own schema. Without a verified commit range the PR check falls back to advisory. This is one project, so confidence is medium. It answers Q4 'periodic review'. No verified source covered CODEOWNERS or event-driven review triggers for intent documents.

### F14 [medium] vote synthesis

Comparison across the verified practices. Table columns: practice | date | type | where intent sits vs what binds | non-goals | currency mechanism | fit for docs-as-code across several repos. All fit ratings are inference.

Sources: https://docs.arc42.org/section-1, https://www.innoq.com/en/blog/brief-introduction-to-arc42/, https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/NNNN-kep-template/README.md, https://raw.githubusercontent.com/rust-lang/rfcs/master/0000-template.md, https://www.allthingsdistributed.com/2006/11/working_backwards.html, https://www.cta.tech/media/1ebl2xah/iso-iec-directives-part-2.pdf, https://ilr.law.uiowa.edu/sites/ilr.law.uiowa.edu/files/2023-02/Stack.pdf, https://docs.structurizr.com/workspaces/enterprise, https://backstage.io/docs/features/software-catalog/system-model, https://microsoft.github.io/hve-core/docs/contributing/documentation-maintenance

Evidence: arc42 | live 2026 docs; INNOQ 2022-08-04 | template authors' advice | S1 goals (orient) > S2 constraints incl. org-wide (bind) > S4 strategy > S9 ADRs | none | goal→strategy table (Tip 1-17) | high per system; needs a solution-level instance. || KEP | upstream master, undated | project process rules | Summary/Motivation/Goals before Proposal; intent merged first | explicit section | staged merge milestones | high for change proposals; per change, not standing. || Rust RFC | master 2026 | project template | Motivation/Rationale justify; Future possibilities non-binding | n/a | none | medium; useful marker for aspirational text. || Amazon PR/FAQ | 2006-11-01 | first-hand (CTO) | PR = why it exists, written first | none stated | none stated | medium; mission from the user's view, no upkeep. || ISO Directives Pt2 | ed. 9.0, 2021-05 | authoritative rules | Introduction informative (reasons, no requirements); Scope normative but requirement-free; provisions bind | Scope exclusions | n/a | high as a labelling convention (informative/normative). || Enacted purposes (Stack) | 2019 | scholarly argument, contested | adopted purpose limits readings vs preamble only orients | n/a | n/a | conceptual: decide whether intent is 'enacted' (ADR-adopted). || Structurizr | v2026 docs | vendor advice | per-repo models + shared system catalog by reference; central landscape generated | n/a | push in CI; generated landscape | high for the multi-repo picture. || Backstage System/Domain | master, undated | framework docs | solution-level catalog entity | n/a | not covered | medium. || hve-core freshness | 2026-11-06 | first-hand project tooling | n/a | n/a | ms.date + 90-day CI gate + weekly issues | high; copyable across repos.

## Refuted (do not use)

- (1-2) The Rust RFC template makes the Motivation section (the user problem and use cases) the primary orienting element, explicitly intended to guide the design, placed before any technical/binding design detail. — https://raw.githubusercontent.com/rust-lang/rfcs/master/0000-template.md
- (1-2) Purpose provisions create no permissions, prohibitions or authorizations of their own. So the rule that a specific provision beats a general one does not let detailed rules override them. The canon only settles conflicts between operative provisions, and neither specific nor general operative provisions may be read to defeat the stated purpose. This is a model for how intent sits above detailed rules without competing with them. — https://ilr.law.uiowa.edu/sites/ilr.law.uiowa.edu/files/2023-02/Stack.pdf

## Caveats (workflow output)

Large coverage gaps. No verified claims on Q5: AGENTS.md, CLAUDE.md, Cursor rules, Copilot instructions, the GitHub Spec Kit 'constitution', Kiro steering files and Anthropic/OpenAI guidance all lack verified evidence. That question is unanswered and should not be filled in from memory. Nothing survived verification on military commander's intent or mission command, constitutions, TOGAF vision and principles inheritance, C4 system landscape, product vision boards, Python PEPs, golden-path policies, subsidiarity, CODEOWNERS, CI link checks or fitness functions. Q2 rests on arc42 Constraints, the Structurizr catalog-by-reference pattern and a legal analogy. Q6 rests only on indirect evidence (arc42 'keep it short' and push detail down; ISO Introduction and Scope carry no requirements; Rust 'future possibilities' does not justify acceptance). No source addressed 'what to leave out' directly. Every software-to-domain mapping is inference: orient/bind, non-goals = ISO Scope exclusions, Backstage System = solution, Stack's canon applied to ADR-adopted intent. ISO was checked against a third-party-hosted 2021 PDF because iso.org returned a Cloudflare 403. Whether a newer edition is live there is unverified. The KEP citation is ingress-nginx's undated copy, though upstream master was confirmed. Structurizr and Backstage pages carry no publication dates. Amazon's source is a 2006 blog post. hve-core is a single project. Stack's position is one scholar's contested argument. Two claims were refuted and should not be used: (1) that the Rust template makes Motivation the primary orienting element; (2) that purpose provisions escape the specific-over-general canon. Two claims had 2-1 split votes (ISO normative/informative mapping; Backstage System as a solution level).

## Open questions handed to later tracks

- What do first-hand sources (GitHub Spec Kit's constitution, Kiro steering docs, AGENTS.md spec, Anthropic/OpenAI agent guidance) say about how coding agents should treat orienting vs binding text, and do any use an informative/normative labelling like ISO's?
- How do military doctrine (commander's intent / mission command) and TOGAF enterprise-vs-segment principles put into words what a subordinate unit takes over by reference versus may add or narrow? Would either give a better model than arc42 Constraints for inheriting the parent organisation's frame?
- Is there documented first-hand use of CODEOWNERS, event-driven review triggers, or CI-checked back-links from ADRs/specs to the intent they serve, beyond time-based freshness checks like hve-core's?
- For a solution of several repos serving several business domains, does the solution-level picture map better to a Backstage Domain or to several Systems, and does anyone report keeping such catalog entities in sync with prose intent docs?

## Sources fetched

| URL | quality | angle | claims |
|---|---|---|---|
| https://docs.arc42.org/section-1 | primary | Software intent-above-decisions frameworks (primary docs) | 5 |
| https://www.industrialempathy.com/posts/design-docs-at-google/ | blog | Software intent-above-decisions frameworks (primary docs) | 5 |
| https://kubernetes.github.io/ingress-nginx/enhancements/YYYYMMDD-kep-template | primary | Software intent-above-decisions frameworks (primary docs) | 5 |
| https://raw.githubusercontent.com/rust-lang/rfcs/master/0000-template.md | primary | Software intent-above-decisions frameworks (primary docs) | 5 |
| https://www.allthingsdistributed.com/2006/11/working_backwards.html | primary | Software intent-above-decisions frameworks (primary docs) | 5 |
| https://www.innoq.com/en/blog/brief-introduction-to-arc42/ | primary | Software intent-above-decisions frameworks (primary docs) | 5 |
| https://irp.fas.org/doddir/army/adp6_0.pdf | unreliable | Non-software intent above rules | 0 |
| https://www.iso.org/sites/directives/current/part2/index.xhtml | primary | Non-software intent above rules | 5 |
| https://lac.org.nz/guidelines/supplementary-materials/designing-purpose-provisions-and-statements-of-principle/ | unreliable | Non-software intent above rules | 0 |
| https://ilr.law.uiowa.edu/sites/ilr.law.uiowa.edu/files/2023-02/Stack.pdf | primary | Non-software intent above rules | 5 |
| https://erskinemay.parliament.uk/section/4977/preamble/ | unreliable | Non-software intent above rules | 0 |
| https://www.canada.ca/en/army/services/canadian-army-journal/articles/2025/short-bursts-rolls-commanders-intent-redux.html | secondary | Non-software intent above rules | 5 |
| https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap20.html | unreliable | Inheriting the parent organisation's frame | 0 |
| https://cloud.google.com/blog/products/application-modernization/platform-engineering-control-mechanisms | blog | Inheriting the parent organisation's frame | 5 |
| https://martinfowler.com/articles/scaling-architecture-conversationally.html | blog | Inheriting the parent organisation's frame | 5 |
| https://docs.structurizr.com/workspaces/enterprise | primary | Multi-repo big picture and drift prevention | 5 |
| https://backstage.io/docs/features/software-catalog/system-model | primary | Multi-repo big picture and drift prevention | 5 |
| https://microsoft.github.io/hve-core/docs/contributing/documentation-maintenance | primary | Multi-repo big picture and drift prevention | 5 |
| https://raw.githubusercontent.com/github/spec-kit/main/spec-driven.md | primary | Intent docs for coding agents (first-hand guidance) | 5 |
| https://kiro.dev/docs/steering/ | primary | Intent docs for coding agents (first-hand guidance) | 5 |
| https://code.claude.com/docs/en/best-practices | primary | Intent docs for coding agents (first-hand guidance) | 5 |
| https://agents.md/ | primary | Intent docs for coding agents (first-hand guidance) | 5 |
| https://arxiv.org/abs/2602.11988 | primary | Intent docs for coding agents (first-hand guidance) | 5 |

Note: sources with 0 claims were rated unreliable/unreachable by the fetch step (ADP 6-0 PDF, NZ LAC guidelines, Erskine May, TOGAF chap20). Sources with claims beyond the top 25 (Spec Kit, Kiro, Claude Code best practices, Google design docs, Fowler, Google Cloud platform blog) were not verified in this track; later tracks read them in full.
