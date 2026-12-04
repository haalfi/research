# Track 5: Multi-repo big picture (Q3) and keeping intent docs current (Q4)

All sources were fetched 2026-12-04 into the scratchpad; every quote below is from a fetched full text.
FH = first-hand (describes real use by the author's organisation); GA = general advice / tool docs.
This track builds on, and does not redo, the Structurizr enterprise pattern, Backstage System/Domain,
the hve-core ms.date gate, the arc42 goal→strategy table and KEP intent-before-design (see earlier tracks).

---------------------------------------------------------------------------------------------------
## Q3: Where does the big picture live when a solution spans several repos, and what stops it drifting?

### 3.1 Docs next to code, with central rendering (Spotify / Backstage TechDocs)
- **Backstage TechDocs docs**, https://raw.githubusercontent.com/backstage/backstage/master/docs/features/techdocs/{README,how-to-guides,FAQ}.md
  (master, fetched 2026-12-04). GA (tool docs), but TechDocs started at Spotify.
  - "Engineers write their documentation in Markdown files which live together with their code".
  - techdocs-ref: "We strongly recommend that the `backstage.io/techdocs-ref` annotation … be set to `dir:.`
    in almost all situations … documentation should be authored and managed alongside the source code".
    There is also a `url:` form that points at "a location completely separate from your `catalog-info.yaml`", e.g. a docs-only repo.
  - "Reference another components TechDocs": "In systems where you might have multiple entities for example a
    System with a Website and an API … you might want to keep the TechDocs in one location". The child Component sets
    `backstage.io/techdocs-entity: system:default/example`, and `techdocs-entity-path` deep-links into one page of it.
    The docs frame this for a monorepo, but the annotation is an entity ref, so it is not tied to a repo (INFERENCE).
  - "Start publishing your TechDocs sites from the CI/CD workflow of each repository" (how-to-guides).
- **Backstage blog, "Announcing TechDocs"** (Gary Niemen, Spotify, 2020-09-08), https://backstage.io/blog/2020/09/08/announcing-tech-docs/ . FH.
  - "Markdown files that live together with the code. During CI, a documentation site is created using MkDocs, and all
    sites are rendered centrally in a Backstage plugin."
  - Use cases: "One component in Backstage equals one GitHub repository, equals one doc site … a code repository with docs or a
    docs-only repository", plus a third case: "a monorepo with distributed documentation, equals one doc site."
  - On trust/freshness (see the disagreement in section 5): "some might say 'last updated' is a key factor. But what about stable,
    good quality documentation that has no need to be updated? … For now, we have landed on surfacing when the documentation was last
    updated, top five contributors, the support channel, owning team, and number of open GitHub Issues."
- **Spotify Engineering, "Solving documentation for monoliths and monorepos"** (Bilawal Hameed, 2019-10-01),
  https://engineering.atspotify.com/2019/10/solving-documentation-for-monoliths-and-monorepos . FH.
  - "README.md across the codebase, or have a single root docs/ folder … works well for … smaller internal codebases because these
    tend to have shared collective ownership. Larger internal codebases often have complex and distributed ownership".
  - Each squad has its own mkdocs.yml, merged via `!include`; "Leverages GitHub Codeowners for configuring multiple owners".
- **mkdocs-monorepo-plugin README**, https://raw.githubusercontent.com/backstage/mkdocs-monorepo-plugin/master/README.md . GA, built for Spotify use.
  - "Support across multiple repositories. Using Git Submodules it is possible to merge documentation across multiple repositories
    into a single codebase dynamically."
  - "Who owns which documentation? What code is it associated with? Bringing docs closer to the associated code … leverage
    folder-based features such as GitHub Codeowners."
- INFERENCE (fit): TechDocs gives one site per entity, not a single solution narrative. The solution-level picture can be the
  System entity's own TechDocs (in the platform repo or a docs-only repo), with app Components pointing to it through
  `techdocs-entity`. Each app keeps its own docs. Nothing here checks that the system page still matches the components.

### 3.2 Central aggregator site pulling docs/ from many repos (GOV.UK, first-hand)
- **alphagov/govuk-developer-docs README**, https://raw.githubusercontent.com/alphagov/govuk-developer-docs/main/README.md
  (main, fetched 2026-12-04). FH.
  - `SKIP_PROXY_PAGES=true` would "avoid fetching remote 'docs/' for each repo (i.e. just build the docs that live within
    govuk-developer-docs itself)". So by default the central site pulls each repo's docs/.
  - CI deploys "when a PR is merged to the default branch" and "on an hourly schedule, to pick up changes to docs included from other repos".
  - `data/repos.yml` is a hand-kept catalog: 135 entries, each with `repo_name`, `type`, `team` (a Slack channel) and often `alerts_team`.
- INFERENCE (fit): this is a close match to the case here. A central repo holds the cross-cutting pages (the solution layer) and a
  catalog of member repos with owners, and the site pulls each repo's docs/ on merge or on a schedule. The scheduled pull keeps
  the published copy fresh, not the text: drift between the central narrative and app docs is still left to people.

### 3.3 Antora: one site from many repos (mechanism)
- **Antora docs**, https://docs.antora.org/antora/latest/how-antora-works/ and .../playbook/configure-content-sources/ (v3.2). GA.
  - "For each remote URL, Antora clones the remote git repository into a local cache … These source files can be stored in a single
    repository, at the root of a repository or in a subpath, or distributed across multiple repositories."
  - The `antora.yml` descriptor "allows the files to be decoupled from the repository in which they live and makes Antora's URL
    agnostic cross references possible."
  - The pipeline allows "custom Antora components, such as a validators, to be inserted into the pipeline".
- INFERENCE: repo-agnostic xrefs, resolved at site build, are a cross-repo link-validity check that comes free with the build.
  MkDocs plus submodules gets the same result by other means.

### 3.4 ADRs: split placement between app repos and a central repo
- **GDS Way, "Documenting architecture decisions"**, https://gds-way.digital.cabinet-office.gov.uk/standards/architecture-decisions.html
  (footer: "last reviewed on 5 March 2026"). FH (GDS internal standard).
  - "Decisions that affect a specific application should be in that application's code repository. You may also want to store
    larger-scale decisions in a central documentation repository."
  - Status is carried by the PR, with no need to write it into the file: "The status of your ADR's pull request (PR) reflects the status of the
    decision until it has been accepted … it can be assumed that an ADR in the main branch … is accepted."
  - "Any ADRs that have not been fully implemented across all the relevant teams should be a topic for your regular discussion and
    review meeting … The work isn't done until the decision is implemented!"
- **Log4brains README**, https://raw.githubusercontent.com/thomvaill/log4brains/master/README.md . GA (tool). Maintenance status not checked: the GitHub API was blocked in this session.
  - "Multi-package projects support (mono or multi repo): notion of global and package-specific ADRs".
  - "One repository per package: in the future, Log4brains will handle this case with a central repository for the 'global ADRs' while
    fetching 'package-specifics ADRs' directly from each package repository. For the moment, all the ADRs have to be stored in a central repository."
- **Backstage ADR plugin README**, https://raw.githubusercontent.com/backstage/community-plugins/main/workspaces/adr/plugins/adr/README.md . GA.
  - "`backstage.io/adr-location` should be a path relative to your `catalog-info.yaml` file or a absolute URL to the directory which
    contains your ADR markdown files." It parses MADR 2.x/3.x.
- INFERENCE: everyone converges on two tiers, with global or solution decisions central and app decisions local. Tools that join the
  tiers across repos are either catalog-driven (Backstage) or not built yet (Log4brains).

### 3.5 System landscape generated from per-repo models, plus CI checks (Structurizr)
- **Structurizr docs**, https://docs.structurizr.com/generate , /inspect , /validate , /workspaces/inspections (fetched 2026-12-04). GA.
  - "The system-landscape subcommand provides a way to merge a number of workspaces to generate a system landscape workspace."
    Example input: "a directory of JSON workspaces (e.g. pulled from a server installation)".
  - `inspect`: "The return code indicates the number of violations that were shown". This can be used as a CI gate.
  - Built-in inspections include "model.softwaresystem.documentation Software system with containers, but no documentation",
    "model.softwaresystem.decisions … but no decisions", "model.element.disconnected", "model.element.noview".
  - The old structurizr/cli README now says it "will not receive any further updates - please migrate to the new consolidated tooling".
- INFERENCE: if each repo has a small workspace, CI can (a) validate and inspect it per repo and (b) rebuild the landscape centrally.
  That catches missing docs, missing decisions and orphan elements, but not prose intent going stale. The model only stays true if
  someone updates it, unless it is generated from code or a catalog (Structurizr's component finder; not checked here).

### 3.6 Fitness functions and drift checks (architecture as code)
- **Tech Radar, "Architectural fitness function"** (Trial, Nov 2017 and May 2018), https://www.thoughtworks.com/radar/techniques/architectural-fitness-function . GA.
  - "provides an objective integrity assessment of some architectural characteristics … architects can communicate, validate and
    preserve architectural characteristics in an automated, continual manner". The book (Ford, Parsons, Kua 2017) was not fetched (UNREACHABLE: paywalled).
- **Thoughtworks, "Fitness function-driven development"** (Paula Paul and Rosemary Wang, 2019-01-11),
  https://www.thoughtworks.com/insights/articles/fitness-function-driven-development . Consulting experience; mostly GA.
  - "fitness functions can help product teams avoid architectural drift … Creating the desired fitness functions — and including them in
    appropriate delivery pipelines — communicates these metrics as an important aspect of enterprise architecture. Regular fitness function reviews…"
- **ArchUnit user guide**, https://www.archunit.org/userguide/html/000_Index.html . GA. "ArchUnit's main focus is to automatically test architecture
  and coding rules, using any plain Java unit testing framework." `FreezingArchRule` records existing violations so that only new ones fail.
- **MADR template**, https://raw.githubusercontent.com/adr/madr/main/template/adr-template.md . GA. Its optional "Confirmation" section
  links the decision to its check: "Is there any automated or manual fitness function? … a test with a library such as ArchUnit can help validate this."
- **Tech Radar Vol. 34 (Apr 2026), "Architecture drift reduction with LLMs"** (Assess), PDF
  https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/04/tr_technology_radar_vol_34_en.pdf . FH (Thoughtworks teams).
  - "Increased use of AI coding agents can accelerate drift from the intended codebase and architecture designs … agents and humans replicate
    existing patterns, including degraded ones." The approach "combines deterministic analysis tools (such as Spectral, ArchUnit or Spring Modulith)
    with LLM-powered evaluation to detect both structural and semantic violations".
  - Same volume, "Curated shared instructions for software teams" (Adopt): it describes anchoring instruction files "into service templates", and
    "anchoring coding agents to a reference application … a live, compilable codebase serves as the source of truth."
  - Same volume, "Skills as executable onboarding documentation": "the challenge of keeping this up to date doesn't go away. However, unlike static
    documentation, executable documentation can help you notice staleness much earlier."
- **Tech Radar, "CALM"** (Assess, 2026-11-04), https://www.thoughtworks.com/radar/languages-and-frameworks/calm . GA.
  - "treats architecture as code rather than relying on static diagrams and documentation that can drift from implementation … define and manage
    architecture in a decentralized way while maintaining a unified view when needed … support validation against the intended architecture."
- **Tech Radar, "Diagrams as code"** (Trial, 2020-10-28) and **"Lightweight ADRs"** (Adopt, May 2018). GA.
  - ADRs: "We recommend storing these details in source control, instead of a wiki or website, as then they can provide a record that remains in sync with the code itself."
  - Diagrams: "easy version control and the ability to generate the DSLs from many sources."
  - No Radar blip named "documentation drift" or "docs as code" turned up (search lead only, not exhaustive).
- INFERENCE (fit): checks can enforce the structural rules that intent implies, such as allowed dependencies, API rules or zones. They cannot check
  mission or non-goals. The 2026 Radar ties the drift risk directly to coding agents, which matches the brief's concern.

### 3.7 Link checking across repos
- **lychee README**, https://raw.githubusercontent.com/lycheeverse/lychee/master/README.md . GA. It "Finds broken hyperlinks … in websites and Markdown",
  ships as a GitHub Action, and has `--include-fragments` (checks anchors), `--remap` ("Remap URI matching pattern to different URI") and `--github-token`.
- markdown-link-check was not fetched (not needed for this verdict).
- INFERENCE: lychee can check cross-repo links to `github.com/org/other-repo/blob/main/...#anchor` with fragments on. With `--remap` it could check
  them against local checkouts instead. I found no first-hand report of an organisation using it for this. Weakness: links pinned to `main` stay
  "valid" even when the target section's meaning changes.

---------------------------------------------------------------------------------------------------
## Q4: How do intent documents stay current?

### 4.1 Ownership
- **SWE at Google, ch. 10 "Documentation"** (Tom Manshreck, 2020), https://abseil.io/resources/swe-book/html/ch10.html . FH.
  - "Like code, documents should also have owners. Documents without owners become stale and difficult to maintain."
  - On the GooWiki: "Because there were no true owners for documents, many became obsolete." Footnote: "around 90% of the documents had no views or updates in the previous few months."
  - "move important documentation under the same sort of source control … Documents began to have their own owners, canonical locations within the source tree".
  - g3doc: "engineers could update the code and its associated documentation in the same change (a practice for which we're still trying to improve adoption)."
  - "Having the documentation exist alongside the source code not only establishes de facto ownership, it makes the documentation seem more wholly 'part' of the code."
  - Canonical docs: "designate canonical documentation: determine the primary source and consolidate other associated documents into that primary source (or deprecate the duplicates)."
- **GitHub Docs, "About code owners"**, raw github/docs content (fetched 2026-12-04). GA.
  - "Code owners are automatically requested for review when someone opens a pull request that modifies code that they own."
  - With branch protection: "Require review from Code Owners" … "an approval from _any_ of the owners is sufficient".
  - The file lives in `.github/`, root or `docs/`, and "the CODEOWNERS file must be on the base branch of the pull request".
  - INFERENCE: CODEOWNERS works per repo. It cannot give one owner for the solution picture across repos unless that picture lives in one repo.
- **GitLab handbook CODEOWNERS**, https://gitlab.com/gitlab-com/content-sites/handbook/-/raw/main/.gitlab/CODEOWNERS (last commit 2026-12-03). FH.
  - "^ denotes an optional set of CodeOwners. Remove it to make approvals required for all MRs to these pages."
  - Separate "[...-approval-required]" sections and "[Controlled-Documents]": "only for documents that are in-scope for Security Compliance's external audits".
  - INFERENCE: this is tiered ownership in practice, with optional review for most pages and required approval for a small set.
    It suggests making solution intent a required-approval path while app docs stay optional. (The handbook pages on this returned 403, likely from Cloudflare; not read.)
- **GOV.UK repos.yml** (3.2): each repo has a `team`. That is ownership kept in a central catalog rather than in CODEOWNERS.

### 4.2 Time-based review dates
- **Google freshness dates** (SWE book ch. 10). FH.
  - "we often attach 'freshness dates' to documentation … metadata in the documentation set will send email reminders when the document hasn't been touched in, for example, three months."
  - Example: `freshness: { owner: \`username\` reviewed: '2019-02-27' }`. "if the document is under source control, that requires a code review … a low-cost means to ensure that a
    document is looked over from time to time … including the owner … with a byline of 'Last reviewed by...' led to increased adoption".
- **GOV.UK Tech Docs Template, page expiry**, https://alphagov.github.io/tech-docs-gem/configure_project/page_expiry_and_review/index.html . GA, used across GDS.
  - Frontmatter `last_reviewed_on: 2018-01-18` + `review_in: 6 weeks`, plus `owner_slack`, "to appoint an individual or team as responsible for keeping the page up to date."
  - "If the page needs to be reviewed, we show a red box saying the page might not be accurate." The "Daniel the Manual Spaniel" bot "will still notify you about expired pages".
- **alphagov/tech-docs-monitor README**, https://raw.githubusercontent.com/alphagov/tech-docs-monitor/main/README.md . FH.
  - "receive notifications when pages in your technical documentation are due for review … scheduled to run once a week".
    Sites expose `/api/pages.json` with `review_by` and `owner_slack`. Several sites are registered in one central Rakefile (gds-way, docs.publishing.service.gov.uk).
  - INFERENCE: this already works across repos. Each repo's site publishes a page manifest, and one central job nags owners.
- **Real-world datapoint (observed 2026-12-04)**: the GDS Way ADR page shows "This page was last reviewed on 5 March 2026. It needs to be reviewed again on
  5 September 2026 by the page owner #gds-way", and also "This page was set to be reviewed before 5 September 2026". It was three months overdue on the day
  fetched. Time-based dates make lapses visible; they do not prevent them. One page only (anecdotal).
- (Earlier track: microsoft/hve-core ms.date 90-day CI gate.)

### 4.3 Event-driven review triggers
- **KEP template** (kubernetes/enhancements, master), https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/NNNN-kep-template/README.md and kep.yaml . FH.
  - "Any PRs to move a KEP to `implementable`, or significant changes once it is marked `implementable`, must be approved by each of the KEP approvers."
  - The release checklist runs across three repos: "Enhancement issue in release milestone, which links to KEP dir in [kubernetes/enhancements]", "User-facing documentation
    has been created in [kubernetes/website]". Note: "This checklist is iterative and should be reviewed and updated every time this enhancement is being considered for a milestone."
  - kep.yaml currency fields are event-based rather than date-based: `status`, `latest-milestone` ("The most recent milestone for which work toward delivery … has been done"),
    `see-also`, `replaces`.
- **GitLab docs workflow**, https://gitlab.com/gitlab-org/gitlab/-/raw/master/doc/development/documentation/workflow.md . FH.
  - "Documentation forms part of the GitLab definition of done"; "if a `~"type::feature"` issue also contains the `~documentation` label, you must ship the new or updated documentation";
    "If not assigned for a technical writer review prior to merging, the developer or maintainer must schedule a review immediately after the merge."
  - "All AI-generated documentation must be reviewed by a Technical Writer."
- **GDS Way** (3.4): open ADRs are reviewed at a regular meeting until implemented across teams. This is a meeting trigger, neither a date nor a PR check.
- **SWE book, design docs**: "It's often useful to review a design document before a product is launched to ensure that the stated goals … remain the stated goals at launch (and if
  they do not, either the document or the product can be adjusted accordingly)." FH. This is a milestone-triggered intent check.
- INFERENCE: for ADR acceptance requiring an intent check, no source shows that exact gate. The closest are the KEP approver gate on `implementable` and MADR "Confirmation".
  One could build it by putting the solution-intent path under required CODEOWNERS and adding a PR-template line in the ADR repo. Not observed in practice.

### 4.4 Links from lower artifacts back to intent (traceability)
- **MADR template** (GA): front-matter `status: "… superseded by ADR-0123"` and `date`. "Decision Drivers" ("a desired software quality, faced concern, constraint or force"),
  plus "More Information … Links to other decisions and resources might appear here as well." No typed "serves goal X" field; links are free text.
- **adr-tools**, https://raw.githubusercontent.com/npryce/adr-tools/master/{README.md,src/adr-link,src/adr-new} . GA.
  - `adr link SOURCE LINK TARGET REVERSE-LINK`, e.g. `adr link 12 Amends 10 "Amended by"`. It writes both directions. `adr new -s 9` marks ADR 9 superseded.
  - INFERENCE: references are "number or partial filename" inside one ADR log. It does not link across repos.
- **kep.yaml** `see-also` / `replaces` hold repo-relative paths (FH, 4.3). Feature gates named in kep.yaml connect intent to code.
- **OpenFastTrace**, https://raw.githubusercontent.com/itsallcode/openfasttrace/main/{README.md,doc/user_guide/reference/input_format_support.md,doc/terminology.md} . GA.
  - Spec items live in Markdown. Code and tests carry tags like `// [impl->dsn~validate-authentication-request~1]` and Markdown carries `<!-- [doc->req~user-guide~1] -->`.
  - "Specification Item Revision: Number in the specification item ID used to invalidate coverage when an item's meaning changes." Defects include "missing, outdated, predated, or unwanted coverage".
  - INFERENCE: this is the strongest mechanism found for "lower artifacts cite the intent they serve, and break when it changes". Bumping `~1`→`~2` on an intent item
    turns every citing ADR, spec or test into "outdated" until someone re-confirms it. It matches the brief's numbered specs cited by code and tests. Multi-repo tracing
    would mean importing several checkouts in one run; whether that works was not verified.
- **Structurizr inspections** (3.5): "software system … but no decisions" is a weak structural link check.

---------------------------------------------------------------------------------------------------
## 5. Disagreements (both positions)

1. **Docs next to code vs a central docs repo.**
   - Next to code: Google ("ideally with the source code it documents"; g3doc), TechDocs ("`dir:.` in almost all situations"), Tech Radar ADRs ("in sync with the code itself").
   - Central or hybrid: GDS Way ("larger-scale decisions in a central documentation repository"), Log4brains (multi-repo currently "all the ADRs have to be stored in a central repository"),
     govuk-developer-docs (central repo plus pulled docs/), KEP (intent in kubernetes/enhancements, code in k/k, user docs in kubernetes/website).
   - INFERENCE: the sources split by scope rather than truly disagreeing. Docs about one component stay local; cross-cutting or solution docs go central or into the System entity.
2. **Time-based vs event-based review.**
   - Time: Google freshness (about 3 months), GOV.UK `review_in`, hve-core 90 days. Cheap, and works across repos via a manifest.
   - Against time alone: Spotify ("what about stable, good quality documentation that has no need to be updated?"). The overdue GDS Way page shows dates lapse.
   - Event: KEP checklist per milestone, GitLab definition of done, SWE pre-launch design-doc review, OpenFastTrace revision bumps.
   - No source argues for one to the exclusion of the other. Google uses both (freshness plus code review).
3. **Immutable records vs living docs.** Log4brains: "an ADR is immutable. Only its status can change … your documentation is never out-of-date!"
   GDS Way allows amending an accepted ADR for clarifications or consequences, "However, if some implementation … has occurred, you should write a new ADR".
   INFERENCE: intent documents are living by nature, so the immutability argument does not carry over to them. They need an owner plus review triggers instead.
4. **Required vs optional doc review.** GitLab handbook: optional `^` sections by default, required approval only for listed pages. GitLab product docs allow a post-merge
   technical-writer review. Strict gating is used sparingly.

## 6. Open gaps
- No first-hand source found for "ADR acceptance must check the solution intent doc" as an enforced gate (closest: KEP approvers, MADR Confirmation).
- No first-hand report of lychee or markdown-link-check used specifically for cross-repo docs links. The Antora xref claim rests on docs, not use.
- No evidence on whether freshness dates measurably improve accuracy. Google says adoption rose with a "Last reviewed by" byline but gives no accuracy data.
  Spotify called trust "the hard problem" (2020).
- OpenFastTrace across several repos and Structurizr landscape generation in CI: mechanisms documented, no observed real use.
- Building Evolutionary Architectures, GitLab handbook frontmatter page (403), and Structurizr's code-derived component finder: UNREACHABLE or not read.
- Repo maintenance status of Log4brains, adr-tools, tech-docs-monitor and mkdocs-monorepo-plugin not verified (GitHub API blocked in this session).
