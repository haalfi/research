# Track 2: Writing intent for coding agents that read docs as instructions (Q5, Q6)

Fetched 2026-12-04. "Verbatim" quotes come from raw text pulled with curl or from raw-markdown pages
(Spec Kit, Claude Code docs, agents.md, Kiro, Codex, the arXiv full texts). Quotes marked (extract) came
through the WebFetch summariser and may be lightly paraphrased. GitHub API dates were blocked
(403, repo not enabled in this session), so the Spec Kit files are dated only as "main @ 2026-12-04".

## A. Sources read in full

### A1. GitHub Spec Kit: `spec-driven.md`, constitution template, `/constitution` command, plan template
- URLs: https://raw.githubusercontent.com/github/spec-kit/main/spec-driven.md ;
  .../templates/constitution-template.md ; .../templates/commands/constitution.md ; .../templates/plan-template.md ;
  .../templates/spec-template.md. `memory/constitution.md` returns 404 at repo root. The command writes
  `.specify/memory/constitution.md` in the user's project.
- Date: undated, main branch as of 2026-12-04. Type: vendor methodology (first-hand for the tool, general for advice). Not empirical.
- What the constitution is: "a set of immutable principles that govern how specifications become code ...
  acts as the architectural DNA of the system". It has nine articles: I Library-First, II CLI Interface, III Test-First,
  IV–VI "intentionally defined by each project's constitution", VII Simplicity, VIII Anti-Abstraction, IX Integration-First Testing.
- The template has 5 principle slots, 2 free sections and a Governance section. The template's own example text:
  "Constitution supersedes all other practices; Amendments require documentation, approval, migration plan" and
  "Use [GUIDANCE_FILE] for runtime development guidance". So the constitution is separate from the day-to-day agent guidance file.
- Binding mechanism (gates): the plan template has "## Constitution Check / *GATE: Must pass before Phase 0 research.
  Re-check after Phase 1 design.*" A violation must be justified in "Complexity Tracking"
  ("Fill ONLY if Constitution Check has violations that must be justified"). spec-driven.md: "These gates act as
  compile-time checks for architectural principles. The LLM cannot proceed without either passing the gates or documenting
  justified exceptions". `/speckit.analyze` checks artifacts against the concrete constitution.
- Versioning and amendment (from the command template): "`CONSTITUTION_VERSION` must increment according to semantic versioning
  rules: MAJOR: Backward incompatible governance/principle removals or redefinitions. MINOR: New principle/section added or
  materially expanded guidance. PATCH: Clarifications, wording, typo fixes". Footer: "**Version** | **Ratified** | **Last Amended**".
  The command also generates a "Sync Impact Report" (version change, modified, added or removed principles, deferred TODOs). It is
  "temporary scratch material for human review of the amendment ... expected to be removed before the amended constitution file
  is committed". spec-driven.md amendment process: "Explicit documentation of the rationale for change; Review and approval by project
  maintainers; Backwards compatibility assessment".
- Writing style rules: "Ensure each Principle section: succinct name line, paragraph (or bullet list) capturing non‑negotiable
  rules, explicit rationale if not obvious." Also: "Principles are declarative, testable, and free of vague language ("should" →
  replace with MUST/SHOULD rationale where appropriate)." Unknowns become `TODO(<FIELD_NAME>)`, so nothing is invented.
- Intent at the spec level (what to leave out): the spec template says "✅ Focus on WHAT users need and WHY / ❌ Avoid HOW to implement
  (no tech stack, APIs, code structure)". Ambiguity markers: "[NEEDS CLARIFICATION: specific question]". This "prevents the common
  LLM behavior of making plausible but potentially incorrect assumptions". It is the closest any source comes to the brief's
  problem ("intent only implied gets guessed").
- "Hierarchical Detail Management": "This implementation plan should remain high-level and readable. Any code samples, detailed
  algorithms ... must be placed in the appropriate `implementation-details/` file".
- Multi-repo: not covered. One constitution per project.

### A2. Kiro steering: https://kiro.dev/docs/steering/
- Date: "Page updated: October 21, 2026" (extract). Type: vendor product docs.
- Steering "gives Kiro persistent knowledge about your project through markdown files" (verbatim).
- Foundation files (in `.kiro/steering/`, always included by default):
  - product.md: "Defines your product's purpose, target users, key features, and business objectives. This helps Kiro understand the
    "why" behind technical decisions and suggest solutions aligned with your product goals." (verbatim)
  - tech.md: frameworks, libraries, tools, constraints.
  - structure.md: file organization, naming, imports, "architectural decisions" (extract).
- Inclusion modes (YAML front matter, which "must be the first content in the file"): `always` (default); `fileMatch` +
  `fileMatchPattern` globs; `manual` (#name in chat); `auto` (needs `name` and `description`; included when the request matches the
  description). CLI V1/V2 auto-load only `always` (extract).
- Hierarchy: workspace `.kiro/steering/` vs global `~/.kiro/steering/`. "In case of conflicting instructions between global and
  workspace steering, Kiro will prioritize the workspace steering instructions." (verbatim). Org layer = "Team steering files can be
  pushed to user's PCs via MDM solutions or Group Policies, or downloaded ... from a central repository" (verbatim).
- AGENTS.md is read globally and in the workspace, including subdirectories ("place an AGENTS.md next to the code it describes").
  AGENTS.md does not support inclusion modes, so it is always included.
- Live references: `#[[file:<relative_file_name>]]` pulls a file into steering (line ranges and folders in IDE/CLI V3). Unresolved
  references leave a visible marker (extract). This lets steering point at existing docs instead of copying them.
- Best practices (verbatim): "One domain per file - API design, testing, or deployment procedures." / "Explain why decisions were made,
  not just what the standards are." / "Never include API keys, passwords, or sensitive data. Steering files are part of your codebase."
- Currency (verbatim): "Review during sprint planning and architecture changes"; "Treat steering changes like code changes - require
  reviews"; also test file references after restructuring (extract).
- Multi-root workspaces: not covered on this page.

### A3. AGENTS.md open format: https://agents.md
- Date: undated. Type: community/vendor format page, general advice.
- "README.md files are for humans: quick starts, project descriptions, and contribution guidelines." AGENTS.md "complements this by
  containing the extra, sometimes detailed context coding agents need: build steps, tests, and conventions that might clutter a
  README or aren't relevant to human contributors." / "Provide precise, agent-focused guidance that complements existing README and docs."
- Contents: project overview, build/test commands, code style, testing, security. Also "anything you'd tell a new teammate belongs here too."
- Nesting: "Place another AGENTS.md inside each package. Agents automatically read the nearest file in the directory tree, so the closest
  one takes precedence ... at time of writing the main OpenAI repo has 88 AGENTS.md files." FAQ: "The closest AGENTS.md to the edited
  file wins; explicit user chat prompts override everything." No required fields. "Treat AGENTS.md as living documentation."

### A4. OpenAI Codex AGENTS.md guide
- URL: developers.openai.com/codex/guides/agents-md, which 308-redirects to https://learn.chatgpt.com/docs/agent-configuration/agents-md. Undated. Vendor docs.
- Chain: global (`~/.codex/AGENTS.override.md` else `AGENTS.md`), then project root down to cwd, "at most one file per directory"
  (override > AGENTS.md > configured fallback names).
- Verbatim: "Codex concatenates files from the root down, joining them with blank lines. Files closer to your current directory override
  earlier guidance because they appear later in the combined prompt." / "Codex stops searching once it reaches your current directory,
  so place overrides as close to specialized work as possible."
- Hard size cap: stops adding files at `project_doc_max_bytes` ("32 KiB by default"). If truncated, raise the cap or split across nested dirs.
- Currency: "Codex rebuilds the instruction chain on every run ... so there is no cache to clear manually." Verify by asking
  `codex ... "Summarize the current instructions."` (extract).
- Content: concise, specific commands and conventions; for review rules "reserve formatting and lint checks for CI" (extract).

### A5. Anthropic Claude Code: memory doc https://code.claude.com/docs/en/memory
- Undated (raw markdown served). Vendor docs, first-hand for mechanics.
- Orienting vs binding, stated outright (verbatim): "Claude treats CLAUDE.md files and auto memory as context. They aren't enforced
  configuration. To block an action regardless of what Claude decides, use a PreToolUse hook instead." / "CLAUDE.md content is delivered
  as a user message after the system prompt, not as part of the system prompt itself ... there's no guarantee of strict compliance,
  especially for vague or conflicting instructions." Managed tier: "Use settings for technical enforcement and CLAUDE.md for behavioral
  guidance". "Settings rules are enforced by the client regardless of what Claude decides to do."
- Hierarchy (load order, broad to specific): managed policy (`/etc/claude-code/CLAUDE.md` etc., "Organization-wide instructions",
  cannot be excluded) > user `~/.claude/CLAUDE.md` > project `./CLAUDE.md` or `./.claude/CLAUDE.md` > local `CLAUDE.local.md`.
  "All discovered files are concatenated into context rather than overriding each other ... instructions closer to where you launched
  Claude are read last." Ancestor files load at launch, subdirectory files load on demand. User vs project rules: "Neither set overrides
  the other: if a user rule and a project rule conflict, Claude may follow either one, so keep the two consistent."
- Modularity: `@path` imports (relative to the importing file, max "four hops"). Imports "don't reduce its context cost". `.claude/rules/*.md`
  with `paths:` globs load only for matching files. Symlinked shared rule sets are allowed. Skills are for task-specific material that
  "only load when you invoke them or when Claude determines they're relevant".
- Multi-repo: `--add-dir` gives file access. Its CLAUDE.md files load only with `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`.
  `claudeMdExcludes` skips other teams' files in monorepos. AGENTS.md is read when there is no CLAUDE.md; a setting can load both.
- What goes in (verbatim): "Keep it to facts Claude should hold in every session: build commands, conventions, project layout, "always do X"
  rules. If an entry is a multi-step procedure or only matters for one part of the codebase, move it to a skill or a path-scoped rule".
  Add to it when "Claude makes the same mistake a second time" / "A new teammate would need the same context". The scope table lists
  "Project architecture" as a project-file use case.
- Style: "Write instructions that are concrete enough to verify" (e.g. "API handlers live in `src/api/handlers/`" not "Keep files organized").
  "Size: target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence."
  "if two instructions contradict each other, Claude may pick one arbitrarily."
- Currency: review periodically; `/doctor prompt-audit` flags "instructions written for older models, references to files or commands
  that don't exist, and files that contradict each other".

### A6. Anthropic Claude Code: best practices https://code.claude.com/docs/en/best-practices (+ large-codebases page)
- Undated. Vendor docs, general advice.
- Core rule (verbatim): "Only write down what Claude can't find by reading the repo, or what it would otherwise spend time rediscovering every
  session." Test: "1. Could it find this by reading the code? 2. Would it actually go and look? If both are yes, leave it out."
  What the repo can't show: "A decision your team made in a meeting"; "Decisions that aren't in the repo"; "Places where the code is
  misleading: an old pattern that's everywhere but that new code must not copy".
- Leave out (verbatim, from "What you can stop doing"): "Describe your architecture and file layout in `CLAUDE.md` | Claude reads the repo
  itself. Only write down what isn't in there." / "Add IMPORTANT or ALL CAPS ... piling on emphasis mostly makes Claude over-apply the rule.
  If it's a rule that can't bend, turn it into a hook or a deny rule." Also: "every line in it takes a little of Claude's attention on
  *every* task".
- Binding split (verbatim): non-deterministic (prompt, CLAUDE.md, skill: "there's no *guarantee*") vs deterministic (hook, deny rule, managed
  setting). "If something has to happen every time, make it a hook, a deny rule, or a managed setting. `CLAUDE.md` is for guidelines, and
  Claude is allowed to decide a guideline doesn't apply." "Keep the enforced set small" ("If you ever find yourself at forty of them...").
- Team procedures go in skills (load on demand).
- Large codebases page (https://code.claude.com/docs/en/large-codebases, undated): two-level split, "Root CLAUDE.md: instructions that apply
  everywhere ... Per-subdirectory CLAUDE.md: conventions specific to that area's stack"; "Each directory's owner typically maintains its file."
  Currency (verbatim): "Review in pull requests"; "Revisit after major model releases: instructions that worked around an older model's
  limitation may become overhead"; Stop hook that proposes CLAUDE.md updates. Scaling: "Per-directory CLAUDE.md files can become hard to
  govern ... Conventions drift, files go stale, and no one owns the root." Fix: move reference material to skills or versioned plugins owned by
  a platform team ("must work across repositories ... package them as a plugin"). For a cross-package change, "Give Claude the whole change in
  one session ... keeps the decisions behind each edit consistent".

### A7. GitHub Copilot custom instructions (docs.github.com)
- URLs: .../copilot/how-tos/configure-custom-instructions/add-repository-instructions ; .../copilot/concepts/prompting/response-customization. Undated. Vendor docs. All extracts.
- Types: repo-wide `.github/copilot-instructions.md`; path-specific `.github/instructions/NAME.instructions.md` with `applyTo:` globs
  (+ `excludeAgent: "code-review"|"cloud-agent"`); `AGENTS.md` anywhere ("the nearest `AGENTS.md` file in the directory tree will take
  precedence"); one root `CLAUDE.md`/`GEMINI.md`. Path-specific and repo-wide instructions are both used when both apply.
- Priority (Copilot Chat on github.com): personal > repository (path-specific > repo-wide > agent files) > organization. "all sets of relevant
  instructions are provided". Other clients (CLI, VS Code, VS) combine files "without a general precedence order".
  "Whenever possible, try to avoid providing conflicting sets of instructions."
- Organization instructions: set by org owners (Business/Enterprise). They apply on GitHub.com sessions and code review, not local clients.
- Content: "an overview of the project, including its purpose, goals, and relevant background", standards, tools/versions. Instructions
  "should be short, self-contained statements" and "broadly applicable to most requests". The suggested generation prompt says "no longer
  than 2 pages", "must not be task specific", and tells the agent to trust the instructions and search only if they are incomplete or wrong.
- May not work well: "Requests to refer to external resources when formulating a response", style instructions, fixed detail level.
- Currency: code review reads instructions "from the head branch", so instruction changes can be tested in the same PR.

### A8. Cursor rules
- docs.cursor.com/context/rules and cursor.com/docs/context/rules both 308-redirect to https://docs.grok.com/build/agents-window/rules
  ("Grok Build" docs that use `.cursor/rules`). The current Cursor-branded page is UNREACHABLE. What follows is from the redirect target (undated), all extracts.
- Types: Project rules `.cursor/rules/*.mdc` (versioned); User rules; Team rules (dashboard, Team/Enterprise); AGENTS.md (no metadata,
  root + subdirs, "combined with parent directories", more specific wins). Modes via `alwaysApply`/`globs`/`description` front matter:
  always, file-matched, agent-requested by description, manual @-mention.
- Precedence: "Team Rules → Project Rules → User Rules ... earlier sources take precedence when guidance conflicts."
  Here the org layer wins, which is the opposite of Kiro (workspace wins) and Copilot Chat (personal wins).
- Advice: "Keep rules under 500 lines"; "Split large rules into multiple, composable rules"; "Reference files instead of copying their
  contents". Avoid copying style guides (use a linter), documenting every command, rare edge cases, duplicating codebase content.
  "Start simple. Add rules only when you notice Agent making the same mistake repeatedly." Check rules into git.

## B. Empirical studies (arXiv; abstracts + relevant full-text sections read)

| Paper | Design | Key finding |
|---|---|---|
| Gloaguen et al., "Evaluating AGENTS.md", arXiv 2602.11988 (v1 12 Feb 2026, v3 read) | 4 agents; SWE-bench Lite + CTXbench (12 repos with developer files); none / LLM-generated / developer file | No significant success gain; cost +20–23% (LLM) / up to +19% (dev). Dev files +2.4% (p=0.21). "Instructions in context files are generally followed", and agents do more testing and exploration. "Context files are not effective at providing a repository overview" (8/12 dev files had one; it did not speed up finding relevant files). With all other docs removed, LLM-generated files *help* (+2.7%), so they are "mostly redundant with existing documentation". Conclusion: they "should only contain specific additional instructions beyond what is already available in the codebase." Length had no significant effect. Python only. |
| Chatlatanagulchai et al., "Agent READMEs", 2511.12884 (17 Nov 2025, v2) | 2,303 files from 1,925 repos (CLAUDE.md, AGENTS.md, copilot-instructions) | Content: testing 75.9%, implementation details 70.8%, architecture 68.1%, system overview 59.0%; security 14.8%, performance 14.5%. Median length 335–535 words. Files "evolve like configuration code through frequent, small additions"; 59–67% modified in multiple commits; median gap about 1 day; deletions negligible. The "Hard"-to-read files "often provide the most complete architectural context". Recommendations (opinion, untested): review checklist asks whether a PR needs a context-file update; "apply semantic versioning ... maintain a changelog"; architecture-section changes approved via CODEOWNERS; risk of "unstructured append-only logs". |
| Lulla et al., "Impact of AGENTS.md on Efficiency", 2601.20404 (28 Jan 2026) | Codex (gpt-5.2-codex), 10 repos, 124 PRs, with vs without root AGENTS.md | Median runtime −28.64%, output tokens −16.58%, "comparable task completion behavior". Correctness not evaluated. This contradicts Gloaguen on cost. |
| Khatri, "Do Context Files Help?", 2607.27250 (28 Jul 2026) | Claude Code + Codex, 17 tasks, 3 repos, 288 runs; none / always-on / selective (topic wiki read on demand) | Correctness unchanged (bounded <10–15pp). "Agents fail on implementation skill ... not missing repository knowledge"; the real file "never converts a near-miss to a pass". Selective delivery cut wasted full-suite test runs and cache footprint. "effort spent on generic context documents may pay off less than effort on task decomposition, tooling". |
| Shanto et al., "Evidence-Based Template", 2611.02383 (2 Nov 2026, v2) | 3,387 files from 1,000 repos, 4 formats | 42.2% of higher-popularity repos keep multiple formats; 16.1% of 386 matched section pairs diverge (none outright contradictory). 40.4% of files have one recorded modification; median one author. Template tiers: Required = Do/Don't rules 81.2%, build, repo structure, tooling, examples, domain models, test/CI, API/interface contracts, architecture/design 54.6%, code style. Gap = security, maintenance/when-to-update 26.6%, ownership 18.8%, git/PR. Recommended = project overview 38.5%, performance. Maintenance triggers: "agent-related errors, repository changes, and periodic accuracy checks" (not validated). Generated files fully preserved developer intent in only 19.4% of categories. |
| McMillan, "Instruction Adherence ... Factorial Study", 2605.10039 (11 May 2026; PDF read) | 1,650 Claude Code sessions, trivial annotation rule; file size 25–500 lines, position, architecture, contradicting secondary file | No detectable effect of size (Bayes-factor-supported null), position, split vs single file, or a contradicting AGENTS.md. Largest effect: compliance falls about 5.6% odds per generated function within a session. Advice: "Focus on content rather than length within this range"; use hooks/linters/CI for rules that must hold. This is in tension with the "<200/300 lines" advice, but only up to 500 lines. |
| Paixão et al., "Instruction Stacks", 2610.37332 (27 Oct 2026; abstract only) | 1,886 agent releases | Harness system prompts and tool definitions change across releases. Inference: the same repo file can behave differently across agent versions, which supports Anthropic's "revisit after major model releases". |

No study tests mission, design-intent or non-goal content specifically. "Architecture" and "overview" are the closest categories studied.

## C. Practitioner write-ups (ANECDOTAL)
- Böckeler, "Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl", martinfowler.com, 15 Oct 2025 (extract).
  First-hand trials. It separates memory bank/steering/constitution ("relevant across all AI coding sessions") from specs ("only relevant
  to the tasks that actually create or change that particular functionality"). "I frequently saw the agent ultimately not follow all the
  instructions" and also saw it "go way overboard because it was too eagerly following instructions". "I'd rather review code than all these
  markdown files." Brownfield adoption was "even more work". She asks whether "we [are] making something worse in the attempt of making it better?"
- Kyle (HumanLayer blog), "Writing a good CLAUDE.md", 25 Nov 2025 (extract). Vendor-practitioner. WHAT/WHY/HOW framing ("tell Claude the
  _purpose_ of the project"). He observed via a logging proxy that the harness tags CLAUDE.md "this context may or may not be relevant", so
  non-universal content gets ignored. "< 300 lines", his root file is under 60 lines. "Prefer pointers to copies" (file:line, because snippets go
  stale); progressive disclosure via `agent_docs/` listed by path; "Never send an LLM to do a linter's job"; don't auto-generate the file.
  The "~150-200 instructions" budget is his claim, not tested.

## D. Cross-cutting answers

Orienting context vs binding rules. Most sources separate two kinds of content, though they draw the line in different places:
- Claude Code and McMillan draw it at the mechanism. Instruction files are "context, not enforced configuration". Anything that must always hold goes into hooks, deny
  rules, managed settings or CI. Anthropic's managed tier makes the same split explicitly: CLAUDE.md for guidance, settings for enforcement.
- Spec Kit draws it at the document type. The constitution holds MUST-level, testable principles, enforced by plan-template gates and
  `/analyze`; exceptions must be justified in "Complexity Tracking". Runtime guidance lives in a separate "[GUIDANCE_FILE]".
- Kiro, Cursor and Copilot draw it at load scope (always / glob / description / manual). This governs relevance, not force.
- Several sources favour rationale: Kiro ("Explain why decisions were made"), Spec Kit ("explicit rationale if not obvious"),
  HumanLayer (WHY = purpose). Anthropic instead advises writing only verifiable statements.

What to leave out (Q6), and who says it:
- Anything discoverable from the repo or existing docs. Said by Anthropic (incl. "architecture and file layout"), Cursor/Grok ("duplicating
  codebase content"), Gloaguen (empirical: overviews don't help, and the files are redundant with existing docs), and agents.md ("complements existing README and docs").
- Style and lint rules that a tool can enforce: Cursor/Grok, HumanLayer, Codex ("reserve formatting and lint checks for CI").
- Task-specific or rare edge cases: Copilot ("must not be task specific"), Cursor/Grok, Claude (move to skills or path rules).
- Secrets: Kiro. Emphasis caps: Anthropic. Copied snippets and content: Kiro (`#[[file:]]`), Cursor/Grok, HumanLayer ("pointers").
- Instructions to consult external resources: Copilot says these may not work well.
- HOW in intent-level specs: Spec Kit ("Avoid HOW to implement").

Hierarchy and multiple repos:
- Org layer: Claude managed CLAUDE.md (cannot be excluded); Copilot org instructions (lowest priority, github.com only); Cursor Team rules (highest
  priority); Kiro global or team steering pushed by MDM (workspace wins).
- Directory layer: nearest file wins (agents.md, Copilot, Codex via concatenation order). Claude concatenates, and "closer" files are just read later.
  On user vs project conflicts, Claude "may follow either one".
- Cross-repo: no source defines a multi-repo intent file. The mechanisms are Claude `--add-dir` (+ env var to load that repo's CLAUDE.md),
  symlinked shared rules, versioned plugins owned by a platform team, Kiro `#[[file:]]` references and global steering, and Codex `~/.codex` global.
  Copilot org instructions are the only server-side org layer, and they cover only some surfaces.

Keeping files current:
- Review instruction files like code: Kiro, Anthropic, Agent READMEs. CODEOWNERS and semver for high-impact sections: Agent READMEs (suggested).
  Spec Kit already implements semver plus a Sync Impact Report.
- Update on repeated mistakes: Claude, Cursor/Grok, Shanto trigger 1. Update on architecture or repo changes: Kiro, Shanto. Update on model releases: Anthropic.
- Tooling: Claude `/doctor prompt-audit` finds stale and contradictory content; Copilot reads instructions from the PR head branch.
- Reality check: 40.4% of files are touched once (Shanto). Where files are maintained, edits are mostly additions (Agent READMEs), and parallel formats drift (16.1% divergent).

## E. Disagreements
- Length: Claude <200 lines; HumanLayer <300; Copilot (gen prompt) ≤2 pages; Cursor/Grok <500 per rule; Codex 32 KiB hard cap.
  Empirical: McMillan finds no adherence effect from 25–500 lines, and Gloaguen finds no length effect on success. Cost does scale with content (Gloaguen).
- Architecture overview: the Claude memory doc lists "Project architecture" as a use case, and Copilot, agents.md and Kiro (structure.md) recommend an overview.
  Claude best-practices calls describing architecture "old advice", and Gloaguen finds overviews unhelpful. Agent READMEs finds 68% of files include architecture,
  and Shanto keeps it Required. So practice and vendor advice diverge from the evidence.
- Effect on cost: Gloaguen finds cost +20%; Lulla finds runtime −29% and output tokens −17%. Khatri finds correctness unaffected, and explains the conflict by agent-specific task difficulty.
- Org vs local precedence: Cursor (team first) vs Kiro (workspace first) vs Copilot Chat (personal first, org last) vs Claude (no override, concatenation).
- Immutability: Spec Kit "immutable principles" yet semver amendments. Böckeler reports both under-following and over-following of instructions.

## F. Fit for a multi-repo docs-as-code intent layer (INFERENCE)
- The evidence argues against an always-loaded file that restates architecture already in the ADRs, target pictures and specs. Gloaguen shows overviews add cost
  and agents do not use them to find files, and his docs-removed ablation suggests the benefit shrinks when good docs already exist, as they do here.
  What the repos cannot show is the useful part: mission, why the design is shaped this way, non-goals, cross-repo boundaries and ownership, misleading legacy
  patterns, and which ADRs are still live. That is close to Anthropic's "decisions that aren't in the repo" and Spec Kit's WHAT/WHY.
- Two layers. (1) A short, always-loaded orienting file per repo, plus one shared one: mission, non-goals, "this repo's role in the platform", pointers to
  the authoritative docs (Kiro `#[[file:]]` / Claude `@import` / plain paths), and precedence among doc types. (2) Binding principles written as a Spec Kit-style
  constitution: MUST statements, testable, with rationale, semver and ratification dates, checked by gates in plan or review templates. Truly hard rules
  go into CI, hooks or deny rules, since every vendor says instruction files are not enforcement.
- Multi-repo distribution has no standard. Options: the shared intent repo is symlinked or imported into each repo's AGENTS.md/CLAUDE.md, or packaged as a
  versioned plugin or skill, or pushed as managed/org instructions. Org-level precedence differs by tool (see E), so the shared layer should not try to
  override repo files. Write it so that conflicts cannot arise.
- Keep a single source and generate or symlink the tool-specific files, given 16.1% divergence when formats are maintained separately (Shanto; agents.md symlink advice).
- Currency: add "does this PR change intent or boundaries?" to review checklists, give the intent files CODEOWNERS, version them, and audit for stale pointers
  (e.g. `/doctor prompt-audit`, link checks). Expect drift by accretion; schedule deletions.
- Non-goals deserve explicit statements. Böckeler saw over-eager following, and Anthropic notes "be ambitious" is needed because Claude reads requests conservatively.
  Agents fill scope gaps both ways, so explicit non-goals bound them. (Inference: no source studies non-goal sections directly.)

## G. Open gaps
- No empirical study of mission, intent or non-goal content in agent files. Studies measure task success on single-repo Python bug fixes, not design conformance
  or architectural drift over time.
- No source specifies a cross-repo or platform-level intent file, or how agents should resolve a conflict between a shared intent doc and a repo file.
- Whether pointing to ADRs (pull) beats inlining summaries (push) is untested. Khatri's "selective" wiki is the nearest test, and its corpus was confounded.
- Cursor's own current docs are UNREACHABLE (they redirect to Grok Build docs). Copilot org-instruction precedence for local clients is not documented.
- Spec Kit file dates are unknown (GitHub API blocked). The Kiro multi-root workspace behaviour was not found.
- Adherence at >500 lines and over long sessions is open; McMillan found within-session decay to be the largest effect.
