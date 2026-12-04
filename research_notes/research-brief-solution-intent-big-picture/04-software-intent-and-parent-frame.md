# Track 4: Software-side intent practices, the parent frame, and what to leave out

Fetched 2026-12-04. Every verdict below rests on a full text fetched in this run, unless it is marked
UNREACHABLE. INFERENCE marks my own reasoning. Builds on track(s) that already covered arc42 1/2/4/9,
KEP, Rust RFC, PR/FAQ, ISO Directives, Structurizr and Backstage. Those are not repeated here.

## Access log
- pubs.opengroup.org (TOGAF 9, 9.1 and 10, including chap20/chap23, the `/m/` mobile copies, the togaf-standard ADM
  and ADM-techniques pages and the pocket guide): **UNREACHABLE**. Every URL answered 200 but was redirected to
  identity.opengroup.org's login page, so it is a sign-in wall, not the network.
- web.archive.org: **UNREACHABLE**. HTTPS gave a connection reset and HTTP gave a 403 from the proxy, so it looks
  like network policy. The archive.org availability API worked and lists a snapshot of TOGAF 9 chap20
  (20240925120632), but I could not open the snapshot. WebFetch also refuses web.archive.org.
- Substitute: **TOGAF 7 (2001), freely published by The Open Group** at opengroup.org/architecture/togaf7-doc/
  (no login needed). I used its Part IV "Architectural Principles" and Phase A "Initiation and Framework". This is
  an old version. In TOGAF 8 and later, Phase A was renamed "Architecture Vision". INFERENCE: the
  principles text (levels, hierarchy, template, five qualities) is the lineage that later versions carried
  forward. The wording "principles may be established within different domains and at different levels" (TOGAF 9)
  appears only in a search snippet, so it is a lead and NOT verified.
- academia.edu copy of the principles chapter: 403 (the site itself). Not used.
- All other sources below: fetched in full (HTTP 200).

---------------------------------------------------------------------------------------------------
## Q1: Practices that put intent above decisions and specs, and how each separates orienting from binding

### 1. TOGAF 7 Architectural Principles (Part IV)
- URL: https://www.opengroup.org/architecture/togaf7-doc/arch/p4/princ/princ.htm. © The Open Group 2001.
  It builds on "Headquarters Air Force Principles for Information Management", June 29, 1998.
- Kind: a standard body's general method, drawing on US Air Force practice. It is not an experience report.
- Definition: "Principles are general rules and guidelines, intended to be enduring and seldom amended, that
  inform and support the way in which an organization sets about fulfilling its mission."
- Template, verbatim: "In addition to a definition statement, each principle should have associated rationale and
  implications statements, both to promote understanding and acceptance of the principles themselves, and to
  support the use of the principles in explaining and justifying why specific decisions are made."
  - Name: "Specific technology platforms should not be mentioned in the name or statement of a principle.
    Avoid ambiguous words ... such as: 'support,' 'open,' 'consider,' ... and look for unnecessary adjectives and
    adverbs (fluff)."
  - Rationale: "Describe situations where one principle would be given precedence or carry more weight than
    another for making a decision."
  - Implications: "The reader should readily discern the answer to 'How does this affect me?'"
- Link upward: "Each architectural principle should be clearly related back to the business objectives and key
  architecture drivers."
- Five qualities: Understandable, Robust ("sufficiently definitive and precise to support consistent decision
  making"), Complete, Consistent, and Stable ("An amendment process should be established for adding, removing, or
  altering principles after they are ratified").
- Orienting vs binding: TOGAF positions principles between the two. "Although specific penalties are not
  prescribed in a declaration of principles, violations of principles generally cause operational problems". On
  precedence: "The rationale for such decisions should always be documented". Its example principle #1, "Primacy
  of Principles", is binding: "Information management initiatives will not begin until they are examined for
  compliance with the principles. A conflict with a principle will be resolved by changing the framework of the
  initiative."
- Size: "Too many principles can reduce the flexibility of the architecture. Many organizations prefer to define
  only high level principles, and to limit the number to between 10 and 20."
- INFERENCE (fit): the Name/Statement/Rationale/Implications template maps cleanly onto one Markdown heading
  per principle. "No technology platforms in the name or statement" fits a top layer that should outlive
  individual ADRs. The binding force has to be declared, because TOGAF itself allows both readings.

### 2. TOGAF 7 Phase A "Initiation and Framework" (the forerunner of Architecture Vision)
- URL: https://www.opengroup.org/architecture/togaf7-doc/arch/p2/p2_initi.htm. © 1998–2001.
- Objective: "to define the relevant business requirements ... based on the principles, business goals and
  strategic drivers of the organization, and to define an architectural vision that demonstrates a response".
- Scope and constraints: "This phase also defines what is in and what is outside the scope of the architecture
  effort and the constraints that must be dealt with. The constraints may be informed by a set of architectural
  principles".
- Binding mechanism: the vision is recorded in a Statement of Architecture Work. "The consensus is represented
  by the sponsoring organization signing the Statement of Architecture Work."
- Checkpoint: "is it fit for the purpose of inspiring subsequent architecture work?"
- TOGAF 9/10 Phase A text: UNREACHABLE (sign-in wall).
- INFERENCE (fit): this is the same shape the brief asks for: vision, in/out of scope, constraints inherited
  from principles, and an explicit adoption act. In a git repo the "signature" corresponds to a merged ADR that
  adopts the vision document. That mirrors how the team already adopts target pictures by ADR.

### 3. C4 System Landscape and System Context diagrams
- URLs: https://c4model.com/diagrams/system-landscape and https://c4model.com/diagrams/system-context (Simon
  Brown, CC BY 4.0, page undated). This is general method guidance.
- Landscape: "a map of the software systems within the chosen scope, with a set of system context, container,
  component, and code diagrams for each software system of interest". Also: "really just a system context diagram
  without a specific focus on a particular software system". Recommended "particularly for larger organisations
  - it's a bridge into the enterprise architecture world."
- Context: "Detail isn't important here ... The focus should be on people ... and software systems rather than
  technologies, protocols and other low-level details." It also shows external systems "you don't have
  responsibility or ownership of".
- Orienting vs binding: purely descriptive. C4 has no normative force.
- INFERENCE (fit): this is the "how the parts fit" picture. Each app repo can hold its own context view and the
  shared platform repo the landscape view. The parent's operated platform appears as external systems the team
  does not own, which draws the parent/child boundary on the diagram.

### 4. Roman Pichler, Product Vision Board and vision tips
- URLs: https://www.romanpichler.com/blog/the-product-vision-board/ (published 2011-05-10, updated 2025-10-13);
  https://www.romanpichler.com/blog/tips-for-writing-compelling-product-vision/ (2014-10-08, updated 2023-02-15).
- Kind: practitioner and consultant. He uses the board himself ("I now use the board for any new idea") and with
  clients, so it is partly first-hand.
- Structure: Vision, Target Group, Needs, Product ("three to five features"), Business Goals. The vision is the top
  section and the other sections "state the strategy to realise the vision".
- Separation: "Your product vision should not be a plan that shows how to reach your goal ... keep the product
  vision and the product strategy ... separate. This enables to change your strategy while staying grounded in
  your vision."
- Vision as a filter, with orienting rather than rule-like force: "it is a first filter for new ideas and change
  requests: Anything that helps you move closer to your vision ... should be considered; anything that doesn't,
  is not beneficial and should probably be discarded."
- Parent frame: "If you choose the company vision for you[r] product, then that's fine. Otherwise make sure that
  the two visions aren't in conflict ... but aligned."
- INFERENCE (fit): the split into a stable vision plus a changeable strategy suits git, because the vision file
  changes rarely and the strategy and target pictures change by ADR. The board is a product-management artefact,
  so its business-goal and target-group cells need translating for an internal platform (domains served, outcomes).

### 5. Google design docs (Malte Ubl, "Design Docs at Google")
- URL: https://www.industrialempathy.com/posts/design-docs-at-google/ (2020-07-06). First-hand insider account
  ("Google engineers ... their first question often is 'Where is the design doc?'").
- Context and scope: "This isn't a requirements doc. Keep it succinct! ... This section should be entirely
  focused on objective background facts."
- Non-goals: "non-goals aren't negated goals like 'The system shouldn't crash', but rather things that could
  reasonably be goals, but are explicitly chosen not to be goals." Example: "ACID compliance". Also: "if it is a
  non-goal you might still select a solution that provides it, if it doesn't introduce trade-offs that prevent
  achieving the goals." So a non-goal means "not required", not "forbidden".
- The doc sits between requirements and code: "given the context (facts), goals and non-goals (requirements), the
  design doc is the place to suggest solutions and show why".
- Cross-cutting concerns are standardised by the org: "Teams should standardize what these concerns are in their
  case." It "can, of course, reference [dedicated docs] instead of going into detail."
- Orienting vs binding: informal ("Rule #1 is: Write them in whatever form makes the most sense"). Binding comes
  from review and consensus, not from the format.
- INFERENCE (fit): the definition of non-goals (plausible goals deliberately excluded, not prohibitions) is
  directly reusable in a Non-goals section and keeps agents from reading a non-goal as a ban. The habit of
  referencing cross-cutting docs supports pointing to the parent's mandatory rules.

### 6. Python PEP 1
- URL: https://peps.python.org/pep-0001/. Status Active, Type Process, created 2000-06-13, page last modified
  2026-11-08. A community-governance primary source.
- Motivation vs Rationale: "Motivation ... should clearly explain why the existing language specification is
  inadequate ... PEP submissions without sufficient motivation may be rejected." "Rationale ... describing why
  particular design decisions were made. It should describe alternate designs ... and related work".
- Explicit force levels by type:
  - Informational: "do not necessarily represent a Python community consensus or recommendation, so users and
    implementers are free to ignore Informational PEPs or follow their advice."
  - Process: "unlike Informational PEPs, they are more than recommendations, and users are typically not free to
    ignore them."
- Living vs snapshot: "Once resolution is reached, a PEP is considered a historical document rather than a living
  specification. Formal documentation of the expected behavior should be maintained elsewhere". "Active
  (Informational and Process) PEPs may be updated over time".
- INFERENCE (fit): this is the cleanest precedent for a typed force header (Informational vs Process) that an agent
  can read mechanically. It also models two lifecycles in one series: decisions freeze, while "Active" meta
  documents (like an intent layer) stay living.

### 7. Diátaxis "Explanation" (relevant, but narrowly)
- URL: https://diataxis.fr/explanation/ (Daniele Procida, undated page). General documentation theory.
- "The perspective of explanation is higher and wider than that of the other three types." "Explanation is
  characterised by its distance from the active concerns of the practitioner. It doesn't have direct implications
  for what they do". Contents: "the bigger picture; history; choices, alternatives, possibilities; why".
- "In explanation, you're not giving instruction or describing facts - you're opening up the topic for
  consideration." "Explanation can and must consider alternatives".
- INFERENCE (fit): the orienting parts of the intent layer (mission, how the parts fit, why) are Diátaxis
  explanation. Any binding parts (principles, non-negotiables) are not explanation, so Diátaxis supports keeping the
  two physically or visibly apart.

### 8. Nygard ADR (2011) and MADR 4: "context" and "decision drivers" as the upward link
- Nygard: https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions (2011-11-15). First-hand:
  "We've been using this format on a few of our projects since early August ... six to ten developers rotate[d]".
  - "Context This section describes the forces at play ... The language in this section is value-neutral. It is
    simply describing facts."
  - "The consequences of one ADR are very likely to become the context for subsequent ADRs ... the large-scale
    responses create spaces for the smaller scale to fit into."
  - "ADRs have been especially useful for capturing longer-term intentions ... By writing these intentions down,
    we don't inadvertently make those future changes harder."
- MADR template: https://raw.githubusercontent.com/adr/madr/main/template/adr-template.md (v4.0.0 2024-09-17,
  plus unreleased wording changes).
  - "Decision Drivers: {decision driver 1, for instance, a desired software quality, faced concern, constraint or
    force}". It is optional.
  - "Confirmation: Describe how the implementation / compliance of the ADR can/will be confirmed. Is there any
    automated or manual fitness function?"
  - "Make the scope of the decision explicit".
- INFERENCE (fit): neither template has a field that names the vision, principle or parent rule a decision serves.
  The upward link is implicit in Context or Drivers. Harmel-Law (below) adds that link explicitly.

---------------------------------------------------------------------------------------------------
## Q2: A solution's intent and the frame its parent sets

### TOGAF 7 principle hierarchy (verbatim; TOGAF 9/10 UNREACHABLE)
- "Depending on the organization, principles may be established at any or all of three levels: Enterprise
  principles ... Information Technology (IT) principles ... Architectural principles". Enterprise-level principles
  serve "as a means of harmonizing decision making across a distributed organization."
- "These sets of principles form a hierarchy, in that IT principles will be informed by, and elaborate on, the
  principles at the enterprise level; and architectural principles will likewise be informed by the principles at
  the two higher levels."
- "Architectural principles will be informed by overall IT principles and principles at the enterprise level, if
  they exist. They are chosen so as to ensure alignment of IT stategies with business strategies and visions."
  Inputs listed: "Enterprise Mission and Plans ... External Constraints ... Current Systems and Technology".
- What is taken over vs added: the lower level is "informed by" the upper level and "elaborate[s] on" it. Nothing
  in the text allows a lower level to relax an upper-level principle. Example #1 makes the principles apply "to all
  organizations within the enterprise".
- INFERENCE: the child refines and elaborates but does not override. It inherits by reference ("informed by") and
  adds its own narrower principles. This matches the brief's parent sets the mandatory rules, the team adds its
  own intent.

### Google Cloud blog, "Beyond guardrails: A taxonomy of platform engineering control mechanisms"
- URL: https://cloud.google.com/blog/products/application-modernization/platform-engineering-control-mechanisms
  (Darren Evans, 2025-08-15). Vendor and general advice. It contains no case data.
- Correction to the brief: the taxonomy has four parts and none is called "mandates". They are golden paths,
  guardrails, safety nets, and manual checkpoints and reviews.
  - Golden path: "a proactive, guiding track that makes the right choice the easy choice ... not about preventing
    bad behavior with a wall".
  - Guardrail: "the hard, non-negotiable backstops designed to protect the fundamental integrity of a platform ...
    It functions like an emergency brake, not a steering wheel ... developers should rarely encounter a guardrail".
  - Safety net: "a reactive control that activates after an error or failure has already occurred".
  - Manual checkpoint: "processes that require human oversight to ensure a platform tenant's activities ... align
    with compliance and governance requirements". "Overly burdensome manual gates can become significant
    bottlenecks".
- "Tenants are the 'why' behind the platform controls." "Build with intent: Consciously decide which type of
  control is most appropriate for each situation."
- Companion post: https://cloud.google.com/blog/products/application-development/golden-paths-for-engineering-execution-consistency
  (2023-09-11). Its golden-path principles include "Be optional. A developer should not be forced to adopt a Golden
  Path if it does not fulfill their needs."
- Spotify (first-hand, with usage data):
  https://engineering.atspotify.com/2020/08/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem
  (2020-08-17). "the 'opinionated and supported' path"; "not to limit or stifle engineers, or set standards for the
  sake of it"; "We try to steer everybody towards the Golden Path." Golden Path tutorials are "Spotify's most read
  and most used technical documentation".
- INFERENCE (fit): this gives the vocabulary for classifying what the parent hands down. Guardrails are taken over
  as non-negotiable and only referenced, not restated. Golden paths are defaults the solution may leave if it
  records why. Manual checkpoints are the parent's review gates. The intent document can say per item which kind
  it is.

### Harmel-Law, "Scaling the Practice of Architecture, Conversationally" (martinfowler.com)
- URL: https://martinfowler.com/articles/scaling-architecture-conversationally.html. Published in parts from
  2021-11-30 to 2021-12-15. First-hand: "I stopped taking architectural decisions. Completely." The radar was
  used "In my most recent usage".
- Parent frame sits outside governance: "technical governance refers to both these [technical strategy and CFRs]
  rather than encompassing them - they contribute to the context within which it operates". "A clear set of
  testable CFRs also helps ... meet the minimum requirements for playing coherently in the shared ecosystem."
- Principles as the alignment mechanism: "the means by which an aligned delivery direction is achieved without
  the need for control." They are team-sourced: "teams which deliver against them need to feel a sense of
  ownership", and "you will rapidly and collectively arrive at 8-15 principles". The adoption of each principle is
  captured as an ADR: "don't fall into the trap of repeating the principle itself".
- Upward link in ADRs: "one thing we ask teams to explicitly flag in their ADRs is not just the principles which
  apply, but also when their decision conflicts with one or more principles." ADRs also carry a "Relevant Radar
  Blips" field.
- Override: "good decisions can go against the principles, but to do so you'll need to state clearly why ...
  Overriding a principle is a significant step ... the decision, and resulting ADR must be clearly argued and
  strongly justified." "if ... a principle changes, call that out as a separate ADR that supersedes the original."
- Gradient of force: principles, then the radar ("a lot more advisory in nature"), then advice ("You need not take
  the advice given, but you have to record it").
- INFERENCE (fit): this is the most directly usable model for the team. Intent and principles live above. ADRs cite
  them and flag conflicts, and a principle changes only by a superseding ADR. Strategy and CFRs come from outside
  (the parent) as context, not as something the team governs.

### Team Topologies (primary site)
- https://teamtopologies.com/key-concepts (undated, fetched 2026-12-04): "Platform team: a grouping of other team
  types that provide a compelling internal product to accelerate delivery by Stream-aligned teams";
  "X-as-a-Service: one team provides and one team consumes something 'as a Service'"; "Thinnest Viable Platform
  ... provide just enough capability without unnecessary complexity."
- https://teamtopologies.com/key-concepts-content/what-is-a-thinnest-viable-platform-tvp (2019-11-07,
  transcript of Skelton and Pais): platforms of the past were "black boxes and teams had to use them - it's
  mandatory to use these things and it was awful". "This TVP could be just a wiki page ... it says we use this cloud
  provider and we only use these services from a cloud provider and here's the way we use them."
- INFERENCE (fit): the parent's operated platform is X-as-a-Service to the team. Its ground rules can be as thin as
  a page of "we use only these services, this way", which supports referencing the parent's page rather than
  copying it. Note the tension: TT criticises mandatory platforms while the brief's parent mandates rules.

### arc42 tips on parent and outer scope (complements track 1's coverage of constraints)
- https://docs.arc42.org/tips/1-1/: "If project scope and system scope are different, you should focus only the
  parts of the requirements that apply to this system." "Less than one page, if possible."
- https://docs.arc42.org/tips/1-22/: if management already maintains a stakeholder table, "you should only
  cross-reference it". https://docs.arc42.org/tips/1-3/: business goals "should already be in the project
  contract".
- https://docs.arc42.org/tips/2-4/: technical constraints include "guidelines from the managements or the
  organisation itself regarding hardware, operations, technology selection, use of products, frameworks or
  reference architectures. Disclose such constraints". https://docs.arc42.org/tips/2-2/: if constraints have
  unreasonable consequences, "negotiate about them with the relevant stakeholders."
- INFERENCE: arc42's pattern for content owned by the parent is to reference it, apply only the subset that fits,
  and negotiate rather than silently deviate.

---------------------------------------------------------------------------------------------------
## Q6: What practitioners say to leave out (explicit statements)
| Source | Leave out / avoid (verbatim or close) |
|---|---|
| Ubl / Google | Context "isn't a requirements doc"; don't "copy-paste formal interface or data definitions" or "complete schema definitions"; "should rarely contain code, or pseudo-code"; docs that "are really implementation manuals" mean no doc was needed; non-goals are not "negated goals like 'The system shouldn't crash'"; aim for 10–20 pages, else "split up the problem" |
| TOGAF 7 principles | no "specific technology platforms" in the name or statement; avoid "support," "open," "consider," "avoid," "manage(ment)" and "fluff"; avoid too many (10–20); "this is motherhood" is a known reaction, but self-evident does not mean observed |
| Harmel-Law | principles "are not practices" (TDD, trunk-based delivery, pairing); not "general principles" ("Keep it simple", "Don't repeat yourself"); not project-planning or quality-management principles; must be S.M.A.R.T.; principle-adoption ADRs must not repeat the principle; strategy and CFRs are outside governance |
| Pichler | no plan in the vision ("should not be a plan"); don't confuse product and vision; no business-goal or money targets in the vision statement (put them in strategy); "Don't make the mistake of listing lots of features. Stick to a maximum of five"; no personas or stories ("product details are best captured in the product backlog") |
| PEP 1 | after resolution, expected-behaviour documentation goes "elsewhere", not in the PEP |
| Diátaxis | "Keep explanation closely bounded" and keep instruction and technical description out ("documentation already has other places for these") |
| C4 context | "technologies, protocols and other low-level details" |
| arc42 tips | requirements outside system scope; more than top 3–5 quality goals in section 1 (move to section 10); a duplicate stakeholder table (cross-reference it) |
| Nygard | large documents ("Nobody ever reads large documents"); keep to one or two pages; no bullet fragments |
| Spotify | (counter-signal) the golden-path tutorial must carry every step. Instruction content belongs in tutorials, not in an intent layer |

INFERENCE (synthesis): the statements agree on three exclusions for an intent layer: (a) implementation detail
(schemas, APIs, code, technology names in principles), (b) plans and roadmaps (strategy separate from vision),
and (c) restated content owned elsewhere (requirements, stakeholder lists, parent rules), which should be
cross-referenced.

---------------------------------------------------------------------------------------------------
## Disagreements (both positions)
1. **Principles binding or guiding.** Binding: TOGAF 7 example "Primacy of Principles": "A conflict with a principle
   will be resolved by changing the framework of the initiative". Guiding: Harmel-Law: "good decisions can go
   against the principles", provided the ADR is "clearly argued and strongly justified". TOGAF itself is ambivalent
   ("specific penalties are not prescribed"). INFERENCE: say which applies per principle. Parent-level rules
   behave like guardrails, and the team's own principles behave like Harmel-Law's.
2. **Who authors principles.** Top-down: TOGAF ("typically developed by the Chief Architect, in conjunction with
   the enterprise CIO, Architecture Board"). Team-sourced: Harmel-Law (after Abbott and Fisher, teams must "feel a
   sense of ownership").
3. **Living vs snapshot.** Living until shipped: Ubl ("If the designed system hasn't shipped yet, then definitely
   update the doc"), while admitting docs drift into "the US constitution with a bunch of amendments". Snapshot:
   PEP 1 ("a historical document rather than a living specification"), Nygard (superseded, never edited). Living
   meta docs: PEP 1 "Active" Process PEPs. Living vision with a pivoting strategy: Pichler. INFERENCE: the intent
   layer is "Active" and living. Decisions stay snapshots.
4. **Golden paths optional vs steered.** Google 2023: "Be optional." Spotify: "We try to steer everybody". The 2025
   taxonomy separates both from non-negotiable guardrails. Team Topologies criticises mandatory platforms.
5. **Non-goals as exclusions vs prohibitions.** Ubl: a non-goal may still be met if cheap. Tracks treating
   non-goals as "out of scope / do not build" (e.g. KEP, covered earlier) lean stricter. INFERENCE: agents need the
   difference stated explicitly.
6. **Size of the principle set.** TOGAF: 10–20. Harmel-Law: 8–15. Pichler: at most 5 features on the board.
   arc42: top 3–5 quality goals.

## Open gaps
- TOGAF 9.2/10 wording on Architecture Vision (Phase A outputs, "Architecture Vision" document) and on the
  principles chapter is UNREACHABLE (Open Group sign-in, Wayback blocked). Only the 2001 TOGAF 7 text was verified.
  Whether later versions changed the hierarchy or the "Primacy of principles" example is unverified.
- No primary source found that specifies how a child document should cite a parent's mandatory rules (by
  reference, pinned version, or copy). Only arc42's "cross-reference" and Ubl's "reference them instead" were found.
- The Team Topologies book text on platform-as-product and "platform as a curated experience" was not fetched.
  Only the website and the 2019 TVP transcript were.
- The C4 pages are undated and normative-free. Structurizr workspace-per-repo was covered by an earlier track.
- No source addresses coding agents reading the intent layer as instructions, except arc42 tip 1-25 (an LLM agent
  reviewing arc42 docs) and Google Cloud's mention of Gemini Code Assist "customized with code and rules". Neither
  addresses orienting vs binding for agents.
- The Pichler "10 Tips for Creating a Product Strategy with the Product Vision Board" (2014, updated 2023) was
  downloaded but not mined.
