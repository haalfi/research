# Track 3: How non-software fields state intent above rules

Scope: Q1 (intent above rules; what orients vs what binds), Q2 (subordinate intent vs parent frame:
taken over by reference, added, narrowed), Q6 (what intent statements leave out).
Fields: military mission command (US Army, USMC, Canadian Army Journal), legislative drafting
(NZ, UK, US/French constitutional preambles), EU conferral/subsidiarity, clinical guidelines (AGREE II).
Retrieval date for all sources: 2026-12-04. Downloads in the track scratchpad, not the repo.

Labels: FULL TEXT = fetched and read the relevant chapter/section in full. EXTRACT = only search
snippet or model-summarised page (a lead, not evidence). UNREACHABLE = could not fetch. INFERENCE = mine.

---

## 0. Source ledger

| # | Source | URL | Edition | Type | Status |
|---|---|---|---|---|---|
| M1 | US Army ADP 6-0 *Command and Control* | https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN47032-ADP_6-0-000-WEB-1.pdf (byte-identical mirror: aviation-assets.info) | 07 July 2026; "supersedes ADP 6-0 dated 31 July 2019" | Primary, official doctrine, first-hand | FULL TEXT (ch. 1 and 3 read) |
| M1' | US Army ADP 6-0 *Mission Command* (2019) | irp.fas.org/doddir/army/adp6_0.pdf; armypubs ARN19189 URLs | 31 July 2019 | Primary | UNREACHABLE: irp.fas.org returns 202 with `x-amzn-waf-action: challenge` (server: cloudflare) after `200 Connection Established`; both armypubs ARN19189 URLs return the site's 404 page; web.archive.org connection reset. **Superseded anyway** by M1. |
| M2 | US Army ADP 5-0 *The Operations Process* | https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN18126-ADP_5-0-000-WEB-3.pdf | 31 July 2019 (current status not re-checked) | Primary, official | FULL TEXT (paras 1-38, 2-100 to 2-108) |
| M3 | USMC MCDP 1 *Warfighting* | https://ClausewitzStudies.org/readings/mcdp1.pdf (marines.mil and usmcu.edu copies 403) | 20 June 1997 text; the later Change 1 (2018, per search extract) NOT seen | Primary (third-party mirror) | FULL TEXT (foreword; ch. 4 "Mission Tactics", "Commander's Intent", "Main Effort") |
| M4 | Rolls, "Commander's Intent Redux: A Counter-Rebuttal", *Canadian Army Journal*, Short Bursts | https://www.canada.ca/en/army/services/canadian-army-journal/articles/2025/short-bursts-rolls-commanders-intent-redux.html | Feb 2025 | Secondary/opinion, first-hand practitioner argument | EXTRACT-grade: curl failed (HTTP/2 INTERNAL_ERROR, then empty reply); read only via a model-summarising fetch, which refused long verbatim passages. Quotes below are short and should be re-checked. |
| M5 | US Army FM 5-0 / FM 6-0 | armypubs | 2022/2024 eds. | Primary | NOT FETCHED (no working URL found; guessed armypubs URLs gave 404). ADP 5-0/6-0 cover the same intent doctrine. |
| L1 | NZ LDAC *Legislation Guidelines* 2021 edition | https://assets.ctfassets.net/6i3jqfgtuxyj/6aiZYGGoVQ4Kym4HcsdhaZ/0c429e6e0446174552aff55a36c073d9/LDAC-Legislation-Guidelines-2021-edition.pdf | 2021 ed., 148 pp. | Primary, official drafting guidance, general advice | FULL TEXT (ch. 1 "Know the purpose", ch. 2, ch. 14.3, 15.3) |
| L2 | NZ LDAC supplementary material *Designing purpose provisions and statements of principle* | https://lac.org.nz/guidelines/supplementary-materials/designing-purpose-provisions-and-statements-of-principle/ | undated | Primary | UNREACHABLE: lac.org.nz is outside the session's allowed network domains (proxy CONNECT 502; WebFetch ENOTFOUND); ldac.org.nz mirror returns site 403 (Azure). Only EXTRACT leads, see 2.2. |
| L3 | UK OPC *Drafting Guidance* | https://www.gov.uk/government/publications/drafting-bills-for-parliament/2024-03-19-drafting-guidance (also 20 March 2014 ed., data.parliament.uk DEP2014-0422) | 19 March 2024 | Primary, official, general advice | FULL TEXT (Part 3.2 Overviews) |
| L4 | UK Cabinet Office *Guide to Making Legislation* | https://assets.publishing.service.gov.uk/media/68c14f2b7596dbfa052bfde2/2025_Guide_to_Making_Legislation_-_September.pdf | September 2025 | Primary, official, general advice | FULL TEXT (para 9.5) |
| L5 | *Jacobson v. Massachusetts*, 197 U.S. 11 (1905) | https://www.law.cornell.edu/supremecourt/text/197/11 | 1905 | Primary (case law) | FULL TEXT of the preamble passage |
| L6 | Conseil constitutionnel, Décision n° 71-44 DC (16 July 1971) | https://www.conseil-constitutionnel.fr/decision/1971/7144DC.htm | 1971 | Primary (case law) | FULL TEXT (considérants 1-2) |
| L7 | Australian OPC drafting directions / Plain English Manual; Canada *Legistics* on purpose clauses | opc.gov.au; justice.gc.ca | — | Primary | UNREACHABLE: opc.gov.au empty reply / 503; the Legistics URL tried was a 404 and search found no purpose-clause page. |
| E1 | Treaty on European Union Art. 5 | https://www.legislation.gov.uk/eut/teu/article/5 (EUR-Lex returned a 202 WAF challenge) | Consolidated TEU as held by legislation.gov.uk (text as of 31 Jan 2020; Art. 5 unchanged since Lisbon) | Primary | FULL TEXT |
| E2 | TFEU Arts. 2, 193, 288 | https://www.legislation.gov.uk/eut/teec/article/{2,193,288} | same | Primary | FULL TEXT |
| G1 | AGREE II Instrument (User's Manual + 23 items) | https://www.agreetrust.org/wp-content/uploads/2017/12/AGREE-II-Users-Manual-and-23-item-Instrument-2009-Update-2017.pdf | May 2009, update Dec 2017 | Primary, appraisal standard | FULL TEXT (Domain 1, item 15) |

---

## 1. Military: commander's intent and mission command

### 1.1 Definition and parts (Q1)
- M1 1-64: "The commander's intent is a clear and concise expression of the purpose of an operation and the
  desired objectives and military end state (JP 3-0)."
- M1 1-66 / M2 2-103: intent "includes the operation's purpose, key tasks, and conditions that define the end
  state." Format is free: "Commanders convey their intent in a format they determine most suitable to the
  situation." Sidebar: "The commander's intent succinctly describes what constitutes success for the operation."
- Key tasks are not assignments. M1 1-67: "Key tasks are those significant activities the force must perform as a
  whole to achieve the desired end state. Key tasks are not specified tasks for any subordinate unit, but they
  may be sources of implied tasks." Each key task carries its purpose: "Commanders include the purpose of each
  associated key task to facilitate subordinate decision making and disciplined initiative."
- End state, M1 1-68: "a set of desired future conditions the commander wants to exist when an operation ends."
- Function: orientation when the plan breaks. M1 1-65: "In execution, the commander's intent guides initiative
  as subordinates make decisions and take action when unforeseen opportunities arise". M1 1-67: subordinates use
  key tasks "when significant opportunities present themselves or the concept of operations no longer fits the
  situation".
- MCDP 1 (M3, ch. 4 "Commander's Intent"): "There are two parts to any mission: the task to be accomplished and
  the reason or intent behind it. ... The task denotes what is to be done, and sometimes when and where; the intent
  explains why. Of the two, the intent is predominant. While a situation may change, making the task obsolete,
  the intent is more lasting and continues to guide our actions." Simplest form: "a simple '. . . in order to . . .'
  phrase following the assigned task", e.g. "Control the bridge in order to prevent the enemy from escaping across
  the river."

### 1.2 What orients vs what binds (Q1)
The doctrine stacks several layers with different force. Grounded in M1/M2:
- **Intent** (purpose, key tasks, end state): the predominant, longest-lived layer; the test for deviations.
  M1 1-80: when exercising initiative subordinates weigh "Whether the action will further the higher commander's
  intent" and "Whether the benefits of the action outweigh the risk of desynchronizing the overall operation."
- **Concept of operations** (the method): M2 2-100: "While the commander's intent focuses on the end state, the
  concept of operations focuses on the way or sequence of actions by which the force will achieve the end state."
  M2 2-106: it "directs the manner in which subordinate units cooperate".
- **Tasks to subordinates** and **coordinating instructions** (binding orders).
- **Control measures** (the hard limits). M1 3-48: "A control measure is a means of regulating forces or warfighting
  functions. ... Control measures include plans and orders, laws and regulations, and unit standard operating
  procedures." M1 3-49: "Graphic control measures are always prescriptive." M1 3-50: some belong to the commander
  alone and "may not be delegated. These include the commanders' intent, unit mission statement, planning guidance,
  CCIRs, and essential elements of friendly information."
- **Freedom by default inside boundaries.** M1 3-52: "Commanders have full freedom of action to conduct operations
  within the boundaries of their assigned area, unless the order establishing the area of operations includes
  constraints." (Everything not constrained is the subordinate's.)
- **When intent beats the order**: M1 1-77: subordinates "follow their orders and adhere to the plan until they
  realize that their orders and the plan are no longer suitable for the situation". M1 1-81: "subordinates must
  depart from their orders when they are unable to contact their commander or when there is a limited amount of
  time ... If doubt exists ... subordinates should act if they can do so within their commander's intent."
  The parallel layer of laws, ROE and control measures does not get the same latitude (M1 1-47 lists "Rules of
  engagement" and "Higher echelon headquarters constraints" as inputs to the level of control). INFERENCE:
  intent licenses departing from the *plan*, never from *constraints*. Doctrine does not say this in one sentence.
- **Accountability does not move**: M1 1-43: "While commanders can delegate authority, they cannot delegate
  responsibility."
- MCDP 1 calls the senior-subordinate relation a "contract" (M3, "Mission Tactics"): "The senior is obligated to
  provide the guidance that allows subordinates to exercise proper judgment and initiative. The subordinate is
  obligated to act in conformity with the intent of the senior ... and not to exceed the proper limits of authority."
- Main effort as a second orienting device (M3): "Like the commander's intent, the main effort becomes a
  harmonizing force for subordinate initiative. Faced with a decision, we ask ourselves: How can I best support the
  main effort?" and "In effect, we have decided: This is how I will achieve a decision; everything else is secondary."
  Main effort is explicitly shiftable: "As the situation changes, the commander may shift the main effort".
- Genre-level separation: MCDP 1 foreword: "This book contains no specific techniques or procedures for conduct.
  Rather, it provides broad guidance in the form of concepts and values. It requires judgment in application."
  The philosophy document is kept separate from the procedure documents.

### 1.3 Nesting under the parent's intent (Q2)
- M1 1-64: "The higher echelon commander's intent provides the basis for unity of effort throughout the force.
  Each commander's intent nests within the commander's intent two levels up."
- M1 1-46 / 2-100: "Understanding the commander's intent two echelons up further enhances unity of effort".
  2-100 adds: "Under mission command, subordinates have an absolute responsibility to fulfill the commander's intent."
- M1 1-65: intent "must be easy to remember and clearly understood by commanders and staffs two echelons lower".
- Subordinate intent does not repeat the parent's purpose. It states its own contribution: M1 1-66 / M2 2-103:
  "When describing the purpose of the operation, the commander's intent does not restate the 'why' of the mission
  statement. Rather, it describes the broader purpose of the unit's operation in relationship to the higher
  commander's intent and concept of operations."
- M2 2-100: "Commanders ensure their mission and commander's intent nest with those of their higher headquarters."
  M2 2-101: "Commanders analyze a mission based on their higher commander's intent, specified tasks, and implied tasks."
- MCDP 1: intent flows top-down: "The intent provided to each subordinate should contribute to the accomplishment of
  the intent a commander has received from above. This top-down flow of intent provides consistency and continuity
  ... and establishes the context that is essential for the proper bottom-up exercise of initiative." There is a duty
  to ask: "A subordinate commander who is not given a clear purpose for the assigned mission should ask for one."
  And "they should understand the intent of the commander at least two levels up."
- Narrowing by the subordinate: M1 3-51: "Commanders tailor their use of control measures to conform to the higher
  echelon commander's intent." A subordinate may add its own control measures for its own subordinates, but these
  sit inside and conform to the higher frame.
- Parent's obligation to keep its frame minimal: M1 3-54: "Effective commanders impose minimum constraints on
  subordinates to enable freedom of action while meeting the overall intent."

### 1.4 What intent and orders leave out (Q6)
- No method or "how": M1 1-73: "Mission orders do not contain directives to a subordinate that dictate how a task
  is to be accomplished. That is the province of the subordinate." M1 1-71: mission orders "emphasize to
  subordinates the results to be attained, not how they are to achieve them."
- No repetition of standing rules: M1 1-73: mission orders are "not an extended list of every task a unit may be
  required to accomplish. It never repeats items that are part of the standard operating procedures or that are
  commonly understood by the force." M1 3-56: "Excessive detail may be a result of emphasizing process or procedure
  rather than an outcome—directing things already addressed in doctrine or standard operating procedures."
- No restatement of the mission's "why" (M1 1-66, quoted above). The method belongs in the concept of operations
  (M2 2-100, 2-106).
- Brevity: M1 1-65: "The more concise the commander's intent, the easier it is to understand and recall."
  MCDP 1: "brief and compelling—the more concise, the better. ... An intent that is involved or complicated will fail
  to accomplish this purpose." Seniors must make purposes clear "in a way that does not inhibit initiative".
- Level of detail is calibrated, not maximal: M1 1-74 sidebar: "neither so detailed that they stifle initiative nor
  so general that they provide insufficient direction." M1 3-56 bullets: "Limit control measures to those necessary
  to effect essential coordination" and "Limit information requirements to the minimum needed".
- Personal authorship: M1 1-65/1-69: "Commanders develop their intent statement personally." M2 1-38 quotes Slim:
  operation orders were written by others, "One part of the order I did, however, draft myself—the intention."

### 1.5 Disagreement: does intent need its own paragraph? (Q6)
- **Doctrine position (M1, M2):** an explicit intent statement with purpose, key tasks and end state, written personally.
- **Rolls (M4, Canadian Army Journal, Feb 2025; EXTRACT-grade):** argues "an explicit statement of commander's
  intent in an operation order is unnecessary" and that the separate paragraph "often leads to unnecessary
  wordiness". His earlier formula was "Intent = Purpose + End State". He states the intent paragraph was not part of
  orders "before the early 2000s", and that Slim's "intention" was the forerunner of today's mission statement, not
  a separate intent paragraph. He cites studies (via Klein and Shattuck) in which purpose appeared in "only 19%" of
  sampled intents and "Only 34% (11 of 32)" of subordinate responses matched the battalion commander's intent.
  He would drop doctrine-era components such as acceptable risk and criteria for success ("excluded, included as
  annexes, or discussed between commanders and staff"). He criticises "a laundry list of tasks" and recommends
  giving "not just a task but also its associated purpose". He still keeps "the mission's purpose two levels above".
- **Counter-position**: a rebuttal by Maj (now LCol) Jon Cox in CAJ 18.2 that defends the explicit paragraph is
  named in M4 but was NOT fetched (UNREACHABLE/not attempted).
- Where they agree: purpose first, two-levels-up context, minimal tasks, no method detail.
  Where they differ: a separate intent block vs purpose carried in each task's "in order to".
- INFERENCE: Rolls's evidence (low purpose rates, 34% match) is evidence that intent statements written as
  boilerplate fail. It is not evidence that purpose is unneeded. The fix both sides support is to tie purpose to
  each task.

---

## 2. Legislation: purpose clauses, overviews, preambles

### 2.1 Purpose drives the design; provisions must trace to it (Q1)
- L1 ch. 2 opening: "The objective of a bill is its backbone and should be identified early in the development process."
- L1 2.1: "The policy objective must be clearly defined and discernible. Achieving the policy objective should drive
  the design of the legislation and all the detailed decisions made when drafting."
- L1 2.2: "Each provision should relate to a policy objective that underlies the legislation. A regular review of the
  content of proposed legislation can also help ensure consistency with the legislative objective, particularly in
  circumstances where the broad policy objectives have not been clearly identified at the outset or have developed
  during the legislative process." (Traceability, plus re-checking as the purpose drifts.)
- L1 ch. 1 "Know the purpose": "A well-articulated purpose should be capable of explaining the regime, guide
  interpretation of its provisions when there is uncertainty, and act as a test for decision making." It "will govern
  how regulators organise themselves and exercise powers under legislation, and how the courts interpret the legislation."
- L1 ch. 1 (interpretation, p. 62): "the purpose of the legislation is a key aid to interpretation. If possible, every
  provision in the legislation should be interpreted consistently with its purpose." It also lists "any preamble,
  the table of contents, headings, diagrams, graphics, examples and explanatory material" as things that "may also
  be considered as part of the interpretation task".
- L1 9.2: where legislation implements a treaty, "it is best practice for the purpose clause of the legislation to
  explicitly state that to help interpretation" (declare the parent instrument you implement).

### 2.2 What orients vs what binds: overview vs purpose clause vs operative text (Q1, Q6)
- L3 3.2.1–3.2.2 (UK OPC 2024): "An 'overview' is a brief summary ... Its purpose is to help the reader to navigate
  through the legislation." "An overview is not usually intended to have any operative effect of its own. It may be
  contrasted with a purpose clause intended to affect the interpretation of other provisions." UK practice thus has
  three tiers: navigation (overview, no effect), interpretive purpose (purpose clause), and operative rules.
- L3 3.2.4: "An overview that merely repeats the headings is unlikely to be helpful." L3 3.2.6: "The main risk of an
  overview is that it will be given some unintended effect by the courts. Risks may be minimised by ensuring the
  overview is accurate and drafting in a way that makes it clear that it is intended merely as a signpost."
  L3 3.2.8: on amendment, "consider whether the overview also requires amendment" (risk of drift).
- L4 9.5 (UK Guide to Making Legislation 2025): "a bill should only contain legislative propositions. ... It can
  sometimes be tempting to ask the drafter to prepare a provision that is not intended to change the law but is
  instead designed to serve some political purpose or to explain or emphasise an existing law. However,
  non-legislative provisions of this sort are likely to go wrong because the courts will be inclined to attribute
  legal effect to them on the grounds that Parliament does not legislate unnecessarily ... consider whether the point
  ... can be made in another way, such as in a ministerial statement to Parliament, in the explanatory notes to the
  bill or in guidance." (Keep orienting text outside the binding instrument, or a reader will treat it as binding.)
- L1 2.3 (NZ) on the same risk: "Legislation or provisions in legislation that expressly provide they have no legal
  effect or that are not intended to be enforced risk needless expenditure of public funds and bringing the law into
  disrepute. If material that does not have a legal effect is enacted ... is there a risk that a court may
  subsequently read in a legal effect to the provision that was not contemplated by the law maker?" It also cautions
  against "obligations already in the common law or other statutes ... proposed to be included in new legislation for
  an educative purpose" (no restating the parent's rules for teaching).
- L2 (NZ supplementary material) UNREACHABLE. EXTRACT leads only (search summaries, unverified): purpose clauses
  should have "a clear function", be drafted "with restraint" and be consistent with the substantive provisions;
  warns against vague aspirational or political statements; purpose clauses must not do the "heavy lifting" of the
  regime; avoid promising more than the substantive provisions deliver; purpose as a yardstick for testing provisions.
  Treat as leads; verify before citing.
- Preambles do not grant power: L5 *Jacobson* (1905): "Although that preamble indicates the general purposes for
  which the people ordained and established the Constitution, it has never been regarded as the source of any
  substantive power ... no power can be exerted to that end by the United States, unless, apart from the preamble,
  it be found in some express delegation of power".
- **Disagreement / counter-example:** L6 Conseil constitutionnel 71-44 DC (1971) decided the case "Vu la Constitution
  et notamment son préambule" and held (consid. 2) that the freedom of association, a fundamental principle
  "solennellement réaffirmés par le préambule de la Constitution", bars prior administrative or judicial authorisation
  of associations. Here the preamble became binding, enforceable law. So whether a preamble binds is a choice each
  legal system makes, not something fixed. INFERENCE: if a parent frame does not say whether its intent text is
  normative, interpreters may later make it binding (the UK L4 and NZ L1 warnings describe this risk).
- Scholarly split on prefatory text (Stack, *Enacted Purposes Canon*, 105 Iowa L. Rev. 283 (2019) vs Scalia &
  Garner's prefatory-materials canon): recorded by an earlier track; not re-verified here per brief.

### 2.3 Subordinate instruments within the parent's frame (Q2)
- L1 14.3: "The empowering Act should clearly and precisely define the permitted scope of secondary legislation and
  the purposes for which it may be made. ... This ensures that the resulting secondary legislation is within the
  limits intended by Parliament." Where a power to amend the Act is delegated: "the empowering provision must be
  drafted in the most limited terms possible ... and it must be consistent with and support the provisions of the
  empowering Act." Definitions carry over: "words used in secondary legislation have the same meaning as in the
  empowering Act".
- Taking over by reference, L1 15.3: incorporation by reference "should be used only if there are clear benefits to
  doing so or it is impractical to do otherwise." Four risks: "Quality ... a common problem if the material incorporated
  was developed for another purpose (for example, guidance)"; "Accessibility—... needs to be accessible to the same
  extent as the legislation that incorporates it"; "Legitimacy—If it is possible to change the incorporated material and
  for those changes to automatically flow through into the legislation, Parliament ... does not have control over the
  content"; "Good process". Benefits: "It can enable the law to be shorter, simpler, and more consistent", lets
  specialists write rules, and keeps standards current.
  INFERENCE: this is the static vs dynamic (pinned vs floating) reference question. A floating reference to the
  parent's mandatory rules hands control of content to the parent. That is right for rules the parent owns, but must
  be stated, and the referenced text must be as accessible as the referring text.

---

## 3. EU: conferral, subsidiarity, proportionality; result vs method (Q2)

- E1 TEU Art. 5(1): "The limits of Union competences are governed by the principle of conferral. The use of Union
  competences is governed by the principles of subsidiarity and proportionality."
- Art. 5(2): "the Union shall act only within the limits of the competences conferred upon it by the Member States in
  the Treaties to attain the objectives set out therein. Competences not conferred upon the Union in the Treaties
  remain with the Member States." (Residual competence stays below; the upper level holds only enumerated powers.)
- Art. 5(3): "in areas which do not fall within its exclusive competence, the Union shall act only if and in so far as
  the objectives of the proposed action cannot be sufficiently achieved by the Member States ... but can rather, by
  reason of the scale or effects of the proposed action, be better achieved at Union level." Enforced via the Protocol
  on subsidiarity with national parliaments as checkers.
- Art. 5(4): "the content and form of Union action shall not exceed what is necessary to achieve the objectives of the
  Treaties." (Same idea as ADP 6-0 3-54 "minimum constraints".)
- E2 TFEU Art. 2: exclusive competence (only the Union legislates; Member States "only if so empowered by the Union or
  for the implementation of Union acts"); shared competence ("Member States shall exercise their competence to the
  extent that the Union has not exercised its competence", and regain it when the Union ceases); supporting competence
  ("without thereby superseding their competence ... shall not entail harmonisation"). Three explicit modes for how
  much room the lower level keeps.
- E2 TFEU Art. 288: "A regulation shall ... be binding in its entirety and directly applicable". "A directive shall be
  binding, as to the result to be achieved, upon each Member State to which it is addressed, but shall leave to the
  national authorities the choice of form and methods." "Recommendations and opinions shall have no binding force."
  This sorts instruments by binding force: whole-rule binding, result binding with free method, and non-binding.
- E2 TFEU Art. 193 (environment): Union measures "shall not prevent any Member State from maintaining or introducing
  more stringent protective measures. Such measures must be compatible with the Treaties. They shall be notified to the
  Commission." Minimum harmonisation: the lower level may tighten (narrow) but not loosen, must stay compatible, and
  must disclose the deviation upward.

---

## 4. Clinical guidelines: AGREE II "Scope and Purpose" (Q1, Q6)

- G1 Domain 1 = items 1–3: "The overall objective(s) of the guideline is (are) specifically described"; "The health
  question(s) covered ... specifically described"; "The population ... to whom the guideline is meant to apply is
  specifically described." The manual says: "Domain 1. Scope and Purpose is concerned with the overall aim of the
  guideline, the specific health questions, and the target population".
- Item 1 criteria: "health intent(s) (i.e., prevention, screening, diagnosis, treatment, etc.)", "expected benefit or
  outcome", "target(s)". Objectives must be "specific to the clinical problem or health topic" (examples given are
  outcome statements such as "Lowering the risk of subsequent vascular events in patients with previous myocardial infarction").
- Explicit exclusions count as scope: item 3, "The explicit exclusion of some populations (for instance children) is
  also covered by this item", e.g. "excludes patients with psychotic symptoms and children". (Non-goals as a scored
  quality criterion.)
- Purpose may live in a separate document: "In some cases, the rationale or need for the guideline is described in a
  document separate from the guideline, for instance, in the guideline proposal."
- The binding layer is held to a different standard. Item 15: "The recommendations are specific and unambiguous" and
  "A recommendation should provide a concrete and precise description of which option is appropriate in which situation
  and in what population group". The manual contrasts this with a "vague recommendation": "Antibiotics are indicated for
  cases with an abnormal or complicated course." Uncertainty must be stated, not hidden: "the uncertainty should be
  stated in the guideline."
- INFERENCE: AGREE splits a document into a scope-and-purpose part (aim, questions, population, exclusions) and a
  recommendation part (specific, conditional, testable). The purpose part is scored on whether it is clear and easy to
  find, not on whether it is precise.

---

## 5. Cross-field synthesis

### Q1: intent above rules; orient vs bind
- Every field uses separate tiers: military intent, then concept of operations, then tasks, then control measures; UK
  law overview, then purpose clause, then operative provisions, then explanatory notes and guidance outside the Act;
  EU objectives, then conferral and competences, then regulation, directive or recommendation; AGREE scope and purpose,
  then recommendations.
- Intent is the most durable layer and the tie-breaker when rules or plans run out (MCDP 1 "the intent is predominant";
  NZ L1 purpose "guide[s] interpretation ... when there is uncertainty, and act[s] as a test for decision making").
- Binding force is labelled at the instrument level (TFEU 288; UK overview "merely as a signpost"). Unlabelled orienting
  text tends to become binding through interpretation (L4 9.5, L1 2.3, L6).
- Intent licenses deviation from the plan or method, not from constraints (M1 1-77/1-81 vs control measures/ROE).
  INFERENCE as to the exact boundary.

### Q2: subordinate vs parent frame
- Taken over: the parent's intent (understood two levels up), its constraints and control measures, its definitions
  (L1 "same meaning as in the empowering Act"), and its standing procedures (never repeated: M1 1-73).
- Added: the subordinate's own purpose, stated as its contribution to the higher intent, not a restatement (M1 1-66);
  its own key tasks, end state and main effort; its own control measures for the level below, conforming to higher
  intent (M1 3-51).
- Narrowed: stricter measures allowed if compatible and notified (TFEU 193); secondary legislation only within the
  purposes and scope the parent set (L1 14.3); residual freedom by default (TEU 5(2); M1 3-52 "full freedom of action ...
  unless ... constraints").
- Parent duties: minimum constraints (M1 3-54; TEU 5(4)); act centrally only when the lower level cannot achieve the
  objective (TEU 5(3)); state purpose so the subordinate need not guess, and the subordinate asks if it is missing (MCDP 1).
- Reference mechanics: incorporating parent material is allowed but risky. It must be accessible, fit for purpose, and
  the floating-update consequence must be explicit (L1 15.3).

### Q6: what intent statements leave out
- The "how" and method (M1 1-71, 1-73; M2 2-100), which belongs in the concept or the rules.
- Restated standing rules and SOPs (M1 1-73, 3-56; L1 2.3 "educative" restatement).
- The parent's "why" restated (M1 1-66).
- Laundry lists of tasks (M1 1-73; M4).
- Aspirational, political or emphatic non-operative text placed inside the binding instrument (L4 9.5; L1 2.3; L2 leads).
- Overviews that merely repeat headings (L3 3.2.4).
- Length and complexity (M1 1-65; MCDP 1).
- Possibly separate risk or success-criteria sections (M4; contested by doctrine).
- Must include instead: purpose, conditions of success (end state), the few key tasks with their purposes, explicit
  exclusions (AGREE item 3), and stated uncertainty (AGREE item 15).

---

## Transferable patterns for a docs-as-code intent layer (INFERENCE)

1. **Three explicit tiers with labelled force.** Mission/intent (orients, is the tie-breaker), target pictures/concepts
   (the method, can be changed by the team), binding guidance/specs (constraints). Put a front-matter field such as
   `force: orienting | binding` on each doc (after TFEU 288 and UK overview vs purpose clause). Agents should treat
   unlabelled text as orienting. Never put normative MUSTs in the intent doc. Wording that only emphasises a rule
   creates ambiguity (L4 9.5).
2. **Intent = purpose + end state + few key tasks (each with "in order to") + non-goals.** Keep it short enough to
   recall (M1 1-65). Name the non-goals explicitly (AGREE item 3) and state open uncertainties (AGREE item 15).
3. **Nest, don't restate.** Open with a reference to the parent organisation's mission or intent (the level above, and
   ideally two levels up). State the platform's purpose as its contribution to that intent (M1 1-66). Do not copy the
   parent's mandatory rules. Link to them and say whether the link follows the parent's latest version (floating) or a
   pinned one (L1 15.3).
4. **Default-freedom clause.** "Within the parent frame and our binding guidance, repos and teams choose their methods"
   (M1 3-52; TEU 5(2)). Agents then know that anything not constrained is a design choice, not a violation.
5. **Narrowing rule.** The team may tighten parent rules (stricter, compatible, recorded in a decision record that
   links the parent rule; after TFEU 193). It may never loosen them. Loosening means an exception request to the parent.
6. **Deviation rule for agents.** When the specs or target picture do not fit a situation, an agent may propose
   departing from the *plan/method* if the change furthers the stated purpose. It may never depart from a *binding
   constraint*. It must record and surface the deviation (M1 1-80/1-81 "report ... when able").
7. **Traceability.** Every decision record or spec names which purpose or key task it serves (L1 2.2). Review the
   intent when purposes drift. Update any overview or summary whenever the docs it summarises change (L3 3.2.8).
8. **Leave out:** how-to detail, restated parent rules or SOPs, task laundry lists, motherhood or aspirational slogans,
   and summaries that only mirror the table of contents.
9. **Minimum-constraint discipline for the parent frame and for the team's own binding guidance** (M1 3-54/3-56;
   TEU 5(3)-(4)): add a binding rule only where coordination across repos needs it.
10. **Authorship.** The accountable owner writes the intent personally. It is not delegated to whoever writes the
    specs (M1 1-65; Slim in M2 1-38).

## Open gaps
- NZ LDAC supplementary page on purpose provisions (L2): UNREACHABLE (lac.org.nz not in the allowed network domains;
  ldac.org.nz returns 403). The most direct "what to leave out of purpose clauses" source is still unverified.
- Australian OPC drafting directions and Plain English Manual on objects clauses, and Canada's *Legistics* on purpose
  clauses: UNREACHABLE or not found.
- ADP 6-0 (2019) not read (WAF challenge or 404). The 2026 edition was used instead; it supersedes 2019 and keeps the
  "two levels up" nesting. FM 5-0 / FM 6-0 (intent format, "should not contain" lists) not fetched.
- MCDP 1 read in its 1997 text. The 2018 Change 1 refinements of intent and main effort were not seen.
- Canadian Army Journal (M4) read only through a summarising fetch. The Cox rebuttal (CAJ 18.2) was not read.
- No source found that states in one sentence that intent never overrides constraints such as laws or ROE (an INFERENCE
  from the ADP 6-0 structure).
- Corporate purpose clauses (articles of association) not covered.
