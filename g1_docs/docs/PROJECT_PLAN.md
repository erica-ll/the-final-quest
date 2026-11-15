# Initial Project Plan — The Final Quest

**Status:** INITIAL / G1 — November 14, 2026  
**Accountable owner:** Student (Executive Producer).  
**Scope of this plan:** Initial working schedule through closure and Finals, with detailed G1→G2 investigations. Later production work is conditional on gate decisions; this is not a G3 scope lock.

## 1. Gate calendar

| Gate / task | Date | Decision / deliverable |
|---|---|---|
| G1 pitch post | **Sun Nov 15, 2026, 11:59 p.m.** | Recording, deck, links to Initial GDD, Configuration and Project Plan |
| G1 in-class review | **Mon Nov 16, 2026** | Selected live presentations / recorded reviews |
| G1 decision | **By Tue Nov 17, 2026** | Instructor: Approve or Hold, corrective conditions if any |
| Two Braintrust replies | **Thu Nov 19, 2026, 11:59 p.m.** | Specific peer comments on fewer-than-two-reply pitches |
| G1 graded feedback | **By Nov 23, 2026** | Graded feedback according to assignment |
| Technical checkpoint | **Mon Nov 23, 2026** | Deployed model call, isolated session state and forced-timeout fallback, in class or by recording |
| First playable recording | **Sat Nov 28, 2026** | Record first playable and agent evidence for combined review; exact submission time not provided |
| Combined G2/G3 review | **Mon Nov 30, 2026** | First playable; Initial Playtest Log; scope-lock plan; Update GDD/Configuration; updated Risk Register; Braintrust notes. Separate G2 experience and G3 feasibility decisions |
| Student-reported presentation | **Wed Dec 2, 2026** | Reserve preparation and rehearsal; format, duration and relationship to course reviews remain unconfirmed |
| Gold recording | **Sat Dec 5, 2026** | Record the Gold candidate and release evidence; exact submission time not provided |
| G4 Final / Pre-Launch Review | **Mon Dec 7, 2026** | Final GDD/Configuration; harness; Gold build; Update Playtest Log; Braintrust notes. Instructor approval applies to the identified build |
| G5 Retrospective / Closure | **Mon Dec 14, 2026** | Final game and AAR; Final Playtest Log; optional extra-credit System Card Response |
| Finals capstone window | **Dec 17–23, 2026** | Engineering & Design Retrospective, recorded walkthrough and live presentation; exact slot not provided |

**Calendar basis:** Later course dates and deliverables above come from the schedule supplied by the student on November 14. Existing G1 details come from the earlier assignment brief. Dates are course commitments; working targets below are producer proposals. Do not infer a time of day for the Saturday recordings. The December 2 presentation is an additional student-reported commitment, not a replacement for November 30, December 7 or Finals. Week 9 also requires silent-playtester notes on three assigned midterm recordings. No hosted public website is added by this schedule; the November 23 deployed-call checkpoint still requires a real working model connection, with the acceptable local/backend arrangement to be verified against course instructions.

## 2. Next experimental goal

> By G2, an external player can inspect a small station environment, use visual clues to complete and verify at least one three-person identity grouping, with no hints in the baseline condition, or with access to a bounded generative hint agent in the agent condition. We will learn whether the puzzle is fair and whether the agent's hints assist without spoiling.

This is a proposed acceptance goal, not a claim of implementation.

**Delivery direction:** Unity 2D with a prebuilt Web version served locally at localhost. Supply source, a matching playable build, and launch instructions; players do not need Unity. Test the documented prerequisites on another machine. No paid website hosting is planned; public hosting is a future consideration. Agent-enabled play also needs a configured backend and internet access; backend setup remains to be specified.

**Architecture direction:** [Data and Hint Architecture](DATA_ARCHITECTURE.md) records the accepted content/progress split, dependency rules and safe candidate flow. Implementation details remain revisable; no custom node editor or full hint decision tree is planned.

## 3. First tasks through G2

| Order | Task / inspectable outcome | Responsible coverage (student accountable) | Dependencies | Proposed acceptance criteria | Status |
|---|---|---|---|---|---|
| 1 | Decide micro-case: 3–4 crew, truth table, 5–8 visual clues, expected inference path and access dependencies | Design / Narrative | None | One unambiguous solution and documented clue→inference map, stable IDs and reviewed safe comparison metadata | TODO |
| 2 | Create Unity 2D project and local Web launch path | Tech | Unity version and local-server setup | Another person can launch a prebuilt Web build at localhost without installing Unity; definitions and separate resettable progress objects follow DATA_ARCHITECTURE.md | TODO |
| 3 | Prototype 1–2 rooms and inspectable hotspots with placeholder art | Art / Tech | Tasks 1–2 | Player can find, revisit and inspect each required clue | TODO |
| 4 | Implement interactive crew manifest + three-correct lock validation | Design / Tech | Tasks 1–2 | Correct full records lock in groups of 3; wrong ones don't; final remainder edge case specified | TODO |
| 5 | Implement staged exploration/unlock logic | Design / Tech | Tasks 1–4 | ALL/ANY conditions work; permanent unlock semantics are explicit; required evidence is reachable without dependency deadlocks | TODO |
| 6 | Establish no-hint baseline and condition selection | Design / Tech | Tasks 1, 3–4 | Baseline can be completed independently; hint requests are unavailable; both conditions share clues, progression and answer validation | TODO |
| 7 | Implement game-side hint candidates, context filter, model adapter, output schema and validator | Tech / QA | Tasks 1, 3–6 | Model sees only discovered observations, confirmed identities and safe candidates; candidate mismatch, abstention, stale/invalid output and the four-second deadline produce a neutral status; play continues | TODO |
| 8 | Run deterministic tests, adversarial prompts and performance/cost measurements | QA / BI | Tasks 2, 4–7 | Check reset/save-load, IDs/references, conditions, candidate eligibility and baseline isolation; logs include leakage attempts, stale replies, timeout/fallback, latency, tokens and all model costs | TODO |
| 9 | Observe at least one external player and record behaviors | Design / QA / BI | Tasks 3–8 | Playtest log separates observations, hypotheses, failures and next change | TODO |
| 10 | Update GDD, Configuration, Plan and risk evidence for combined G2/G3 | Producer + all roles | Tasks 1–9 | Docs match actual build, claims supported by evidence, unverified issues identified | TODO |

### 3.1 Working schedule and effort assumptions

The student has reported no other fixed commitments except the December 2 presentation, but has not supplied available hours. The following are initial estimates of student hands-on work, including assistant-assisted implementation, review, integration and presentation. They are not measured velocity, promised availability or autonomous agent capacity. Keep a work log and re-estimate after the November 23 checkpoint. If available time is below the estimate, cut optional scope first and report any required work that no longer fits.

| Working window | Target / inspectable outcome | Links to tasks | Initial effort, excluding reserve |
|---|---|---|---:|
| Nov 14–15 | Review G1 documents and pitch; check links; rehearse and record 3–5-minute concept pitch; submit by the known deadline | G1 preparation | 4–6 hr |
| Nov 16–18 | Complete the three assigned midterm silent-playtester notes; address gate conditions; choose a 3-person incident and 5–8-clue inference map; select Unity version/provider; verify one Web export and local backend connection. Begin implementation after G1 approval | 1–2; early 7 | 6–8 hr |
| Nov 19–20 | Submit two specific Braintrust replies; implement placeholder room/hotspots, separate progress and the manifest; recruit an external player and backup | 3–4; prepare 9 | 5–7 hr |
| Nov 21–22 | Exercise the smallest real hint path with isolated sessions; force timeout; verify no state corruption; capture checkpoint evidence | early 7–8 | 5–7 hr |
| Nov 23 | Show checkpoint; record actual model/settings, latency/cost and failures; re-estimate remaining work | 7–8 | 1–2 hr |
| Nov 24–25 | Complete a no-hint case and group lock; finish necessary access conditions, safe candidates and rejection checks; run first external observation by Nov 25 | 4–9 | 5–7 hr |
| Nov 26–27 | Repair blockers, retest changed behavior, update Playtest Log and GDD/Configuration/Risk Register; prepare explicit G3 scope proposal and recording | 8–10 | 4–6 hr |
| Nov 28 | Record and submit the first playable; preserve the reviewed build/configuration identifiers | G2/G3 package | 1–2 hr |
| Nov 29–Dec 1 | Prepare for Nov 30 review, address conditions and turn the accepted G3 scope into the production baseline. Target integrated agreed features (Alpha) by Dec 1 | Conditional production | 4–6 hr |
| Dec 1–2 | Prepare/rehearse the Dec 2 presentation using the reviewed prototype and honest limits; freeze planned release content (Beta) by Dec 2 if feasible | Additional presentation; production | 3–4 hr |
| Dec 3–4 | Fix, verify and polish locked content; complete harness, executable extension/role-use evidence, launch instructions, asset audit, Final GDD/Configuration and Update Playtest Log | Release preparation | 7–10 hr |
| Dec 5–7 | Record Gold candidate Dec 5; preserve the build; present G4 evidence Dec 7. Gold status is conditional on instructor approval | G4 package | 2–3 hr |
| Dec 8–14 | Showcase the approved build; play the three assigned classmates' builds; finalize observations, six-section AAR and archive for G5. No extra G5 recording is planned | G5 closure | 4–6 hr |
| Dec 15–16 | Assemble Engineering & Design Retrospective, recorded walkthrough and capstone materials | Finals preparation | 4–6 hr |
| Dec 17–23 | Rehearse and give the live capstone at the assigned slot | Finals | 2–3 hr |

**Reserve:** Hold a separate 6–8 hours before the November 28 recording for integration failures, player availability and retests, and 3–4 hours before December 5 for release fixes. Do not pre-allocate reserve to additional content. The Nov 16–28 estimate is 33–47 hours including reserve (roughly 18–25 hours per week); Nov 29–Dec 7 is 19–27 hours including reserve. These are a proposed workload to review, not confirmed student capacity. G1 and later closure/Finals work are additional. If these hours are unavailable, revise the plan rather than rely on unrecorded overtime.

### 3.2 Critical path, cuts and production commitment

- Work first toward one room, three identities, 5–8 clues and one complete independently solvable case. This is the scheduling minimum proposal, not a change to the aspirational full-game vision. A second room or fourth identity is optional until evidence and capacity justify it.
- The dependency chain is case logic → readable evidence/manifest → no-hint solve → safe candidate integration → player observation/fixes → Nov 28 recording. Run a minimal live model/timeout spike alongside the early case work so the Nov 23 checkpoint does not wait for final art. This spike is technical evidence, not proof of a fair puzzle or useful hint.
- At Nov 23, if Web/backend integration is unreliable, use reserve and simplify the interface. Do not add rooms. At Nov 25, if the case is not independently solvable, repair the existing clue chain before adding optional content. If no external observation has occurred, prioritize recruiting/rescheduling and disclose the missing evidence.
- G3 on Nov 30 must select a feasible release scope from observed evidence. The 6–8-room, 13-person game is not a December 5 delivery promise. The default recommendation is to polish the verified micro-case; expand only with an explicit task estimate, remaining capacity and approval. Record final-record handling if the selected count requires it.
- Alpha (Dec 1) and Beta (Dec 2) are internal targets, not extra course gates. A missed target triggers scope review and recorded corrective work. Preserve testing and submission preparation. If required agent evidence is incomplete, do not present a disabled model as a completed comparison.
- Configure and exercise production roles incrementally during their tasks, including independent QA handoffs. Finish the executable extension's actual handlers, manifest, run instructions and tests during prototype/production, not as a final documentation-only exercise. Verify syllabus manifest fields before implementation is committed.
- From G2, Asana owns current tasks, dependencies, weekly PPP and gate decisions; this document remains the initial roadmap. Select the model/provider and record a bounded trial budget before running live evaluations.

## 4. Risks, scope cuts and contingent actions

### 4.1 Six-dimension Risk Profile

This profile expands slide 10 of the student's *Unlisted — G1 Concept Pitch* draft (November 2026), retaining its six ratings while updating the supporting reasoning for the current Unity/local-Web and candidate-based hint direction. Ratings are initial judgments of uncertainty, not measured probabilities. No playable, live model benchmark or external playtest currently verifies feasibility.

| Dimension | Rating | Current evidence and reason | Mitigation / responsible coverage | Next check and contingency |
|---|---|---|---|---|
| **IP / Concept** | **Medium** | The intended game uses original station content and identifies borrowed design principles rather than reused third-party assets. The student has compared three concepts and explored generated retro 2D imagery. Exact plot, release assets and applicable asset/font/audio terms remain unsettled; visual exploration does not establish either puzzle quality or permission to reuse a specific asset. | Design / Art / Narrative / Release: keep a reference and asset-source record; review applicable terms; manually verify clue-bearing details. Develop an original incident and cast rather than reproducing a reference plot. | At micro-case selection, explain what each reference contributes; before integrating an asset, record its source and permitted use. Replace unclear-rights material with original or clearly permitted assets; simplify visual detail if generation cannot preserve evidence. |
| **Business / Audience** | **Medium** | The target is players who enjoy environmental deduction. Observable behaviors are specified in the GDD, but no external audience observation or confirmed tester recruitment supports the motivation hypothesis yet. This course prototype does not assume commercial demand. | Design / BI / QA: recruit at least one external player for G2, record their familiarity with deduction games, and observe evidence comparisons and explanations rather than only completion. Keep onboarding legible to someone unfamiliar with the story. | Before the G2 session, confirm a participant and usable build; after the session, compare behavior with the hypothesis. If recruitment fails, seek another external participant and report the missing evidence rather than substitute self-testing. If clues look decorative or the manifest is confusing, revise affordances before adding content. |
| **Technology** | **High** | Unity UI is familiar to the student, but this project's Web export, local launcher, backend, candidate filter and hint validator are not implemented or tested. Safe JSON does not guarantee non-spoiling prose. No selected model has demonstrated useful hints within the four-second total deadline or session spending cap. | Tech / QA: verify a minimal Unity Web build at localhost early; separate content from progress; implement explicit safe projections, eligible candidates, deterministic validation, spending limits and a four-second deadline. Test malformed, leaking, stale and unavailable outputs. | Before content expansion, run the local build on another machine; before player-facing AI use, inspect adversarial cases and measure successful-hint latency, timeout rate and all model costs. Reduce candidate/context size or hint specificity if needed. Reject unsafe/late output and continue without hints. Disabling the agent preserves the baseline but leaves the planned comparison incomplete. |
| **Team** | **Medium** | The student retains creative and production decisions and knows Unity UI editing. G1 role allocation is confirmed, but executable role configurations, independent QA handoffs and role-specific evidence are pending. Agent output still consumes student review time; delegation is not proof of additional capacity. | Producer / all roles: use bounded tasks, named inputs, acceptance criteria and inspectable handoffs; separate proposals from student decisions. Configure role instructions incrementally and record actual use. Reserve review time for story logic and clue-bearing art. | At each task handoff, verify that the recipient can use the artifact and that the student can explain it. Before G2, review missing role coverage and remaining review workload. Reduce concurrent work and optional output if review becomes the bottleneck; keep critical decisions with the student. |
| **Genre / Mechanics** | **High** | The visual deduction loop and three-record confirmation rule are specified, but no implemented micro-case establishes fair solvability, readable identities or useful confirmation feedback. The 13-record remainder is unresolved. Access dependencies and deduction-support relations are designed separately but not checked in a build. | Design / Narrative / QA: author one 3-person core case with 5–8 clues and an explicit evidence-to-inference map; inspect ambiguous observations, alternative explanations and access deadlocks. Verify the case is solvable without AI, then observe an external player. | Before adding rooms or a fourth prototype identity, check that the first complete group can be inferred and confirmed. Record whether the player explains answers from evidence or merely guesses. Revise ambiguous clues and feedback; narrow to one room and three identities if necessary. Specify remainder handling before any case requires it. |
| **Timeline** | **High** | Mystery logic, clue art, UI, Web delivery, AI boundaries and testing depend on a coherent small case. These systems remain unimplemented; course dates are now recorded, but available hours and implementation velocity remain unverified. The pre-G2 workload is estimated at 33–47 hours including reserve, so schedule feasibility is still conditional. The 6–8-room, 13-person game remains aspirational. | Producer / all roles: build one end-to-end case first, use placeholder art, prioritize the no-hint loop and local launch, then integrate bounded hints and testing. Keep 1–2 rooms and 3–4 identities as an upper prototype envelope, with one room and three identities as the first cut. Reserve time for external observation and fixes once capacity is known. | Recheck the critical path at Nov 23 and Nov 25, using actual progress and confirmed available hours. Cut optional rooms, side trails, portraits and animation before extending content. If the core loop or agent comparison cannot fit, document the limitation and propose a reduced gate commitment rather than claim completion. |

**Shared cause among High ratings:** Technology, Genre / Mechanics and Timeline depend on the same unproven end-to-end micro-case. Unclear clue logic causes art changes, invalidates candidate metadata and requires repeat tests; late integration then reduces time for observing players. These are coupled risks, not three independent problems. Build and inspect one small, independently solvable case before scaling content or polishing the full game.

### 4.2 Operational risks and scope cuts

| Risk | Early signal | Mitigation / cut |
|---|---|---|
| Puzzle logic unclear or unsolvable | Test player guesses without explaining clues | Redesign one micro-case before making additional rooms |
| Hint leaks hidden identities | Adversarial prompt or playtest exposes answer | Restrict context; reject output; lower permitted hint specificity; show a neutral hint-unavailable status and continue without a hint |
| Art is inconsistent or unreadable | Player cannot distinguish portraits or necessary objects | Fix visual silhouettes and hotspot affordances manually, prioritize clue legibility |
| Timeline overload | Required systems incomplete near G2 | Cut to one room and three identities; preserve full core loop and comparison |
| Model too slow/expensive | Budgeted benchmark exceeds threshold | Shorten prompt/output; reduce calls; disable hints when necessary while documenting agent limitations and any incomplete comparison |

The student remains accountable for these risks. Role labels identify delegated work, not authority to approve a gate. Reassess ratings after prototype, model and player evidence; carry operational risks into Asana from G2.

## 5. Coordination, handoff and gate decision

- G1 may use this simple Markdown plan in the repository. **From G2, tasks and decision tracking move to Asana**, with owners, acceptance criteria, dependencies, weekly PPP and fuller Risk Register as required by GDF.
- Student makes creative and production decisions; delegated production agents prepare proposals and inspectable evidence. Instructor decides Approve/Hold at gates.
- **Requested G1 approval:** Prototype one environmental deduction micro-case, group-lock manifest validation, no-hint baseline, and bounded generative hint agent with a separate validator.
- **If Hold:** The following are proposed corrective deliverables, subject to the instructor's actual conditions. A G1 correction need not be a completed playable or live benchmark unless requested.

| Hold concern | Proposed correction before requesting reconsideration | Reviewable acceptance |
|---|---|---|
| Mystery is unclear or evidence is insufficient | Supply a three-person truth table and 5–8-clue inference map | Explain how all required fields can be inferred; flag alternative explanations and unresolved validation/remainder rules |
| Scope is not credible | Reduce to one room and three identities; revise tasks and effort against the Nov 23/28 deadlines | Identify the full inspect→deduce→submit→confirm loop, removed work and remaining test/recording reserve |
| Agent behavior or knowledge boundary is unclear | Supply a concrete filtered request, eligible-candidate example, proposed output schema and forbidden-context list | Show where hidden facts are excluded and how a candidate is selected without supplying a solution |
| Safety/failure behavior is insufficient | Supply reproducible planned leakage, timeout and session-isolation cases, or run evidence if available | Define expected rejection/unavailable behavior, preserved progress and the four-second total deadline; identify unverified cases |
| Baseline comparison is not accepted | Present the current no-hint experiment and ask which adjustment is required | Record the instructor's requirement and its effect on tasks/scope; do not rename the no-hint condition as a scripted hint system |

The student decides what revision to propose; the instructor decides whether the correction is sufficient. Later gates require evidence appropriate to that gate, not only these G1 plans.

## 6. Next user decisions needed

1. Confirm available work hours against the proposed estimates; confirm the Dec 2 presentation format/duration and the exact Finals slot when assigned.
2. Story and three-person prototype clue graph.
3. Unity version, localhost launch prerequisites, Web build distribution, repo subdirectory and branch name.
4. Hint trigger/model/provider and budgeted evaluation setup.
5. Final handling of 13 records with a three-record lock mechanic.
