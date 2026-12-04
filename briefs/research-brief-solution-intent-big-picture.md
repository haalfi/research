# Research brief: where a multi-repository platform states its intent and its big picture

## Goal

We want to learn how teams write down what a whole solution is for (its mission, its design intention, what it deliberately does not do) and how its parts fit together, in a form that stays true as the parts change. Our rules are already written as decision records, target pictures per concern and specs, but nothing above them says why the solution exists or how it hangs together across its repositories. We want to choose a structure for that layer that fits our way of working, not copy a generic template.

## Context

- Documentation is Markdown in git, next to the code, reviewed in pull requests.
- The solution spans several repositories: a shared platform repository, one repository per self-contained application, deployment configuration, infrastructure code and a docs site.
- Below the missing layer: decision records (one decision each, with a status), target pictures per concern that a decision record adopts, and numbered specs that code and tests cite.
- Standing guidance documents sit beside them and bind every change: the process, testing, and where content goes and how it is written.
- Coding agents read these documents and act on them, so intent that is only implied gets guessed.
- The solution is an internal platform serving several business domains: it connects bought tools, vendor data and core systems where no product covers the need.
- The parent organisation sets the frame every solution works within: governance, mandatory rules, the operated technical platform and infrastructure, and the ground rules for teams building on it.

## Questions

1. Which documented practices place vision, mission or design intent above decision records and specs, and how does each separate what orients from what binds? Look beyond software development too, to any field that states intent above its rules. (Examples only, neither complete nor preferred: arc42, TOGAF architecture vision and principles, C4 system landscape, product vision boards.)
2. How does a solution's intent relate to the frame its parent organisation sets: what does it take over by reference, and what may it add or narrow?
3. Where do teams with a solution spread over several repositories keep its big picture, and what keeps that picture from drifting away from the repositories?
4. How do intent documents stay current: ownership, review triggers, and links from lower artifacts back to the intent they serve?
5. What is published, first-hand, on writing intent for coding agents that read documentation as instructions?
6. What do practitioners say such a document should leave out?

## Bring back

- Per practice: source links, publication date, first-hand experience or general advice, and its fit for docs-as-code across several repositories.
- One comparison table across the practices.
- Where sources disagree, both positions.

## Out of scope

- The content of our mission or vision.
- Choosing a docs-site or diagram tool.
- A general survey of enterprise architecture frameworks beyond their fit for this layer.
