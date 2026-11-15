# Codex Project Context / Conversation Handoff

**Read this first when assisting on the space-station final project.** This is a **curated project brief**, not a full export of chat memory. Confirm current decisions in `GAME_DESIGN_DOCUMENT.md`, `CONFIGURATION.md` and `PROJECT_PLAN.md`; these three are the authoritative working documents.

## Repository context

- Course provides a shared repository. For the midterm, the student made a personal **midterm branch** and a personal project subdirectory inside that branch, then worked in a local clone with Codex.
- For this final, **the exact course workflow, new branch name and subdirectory are not yet confirmed**. Do not create a nested `.git` repository or push to a shared course branch without the student's approval. A “personal sub repo” may just mean a personal folder inside the course repository.
- Suggested workflow once approved: create/checkout appropriate personal final branch → copy `docs/` into student project folder → commit → link GitHub Markdown files in CourseWorks G1 thread.

## Design decisions already made

- Working title: **The Final Quest**.
- Platform/delivery: Unity 2D exported to Web, played in a desktop browser at localhost using prebuilt files and a local HTTP server. Players do not need Unity; rebuilding source does. Provide source, matching build, and launch instructions. Unity version and launcher prerequisites remain open. No paid website hosting initially; public hosting is a future consideration. AI requires a credential-protecting backend and internet access; backend setup remains open.
- Genre: narrative deduction; infer crew name, role/identity, fate, and portrait matching from environmental evidence.
- Setting: isolated retro-science-fiction space station/ship, aftermath of a crisis; concern for loneliness, survival instinct, moral ambiguity, interpersonal trust and motives.
- Style: fixed-scene **2D / 2.5D** rooms, flat-color hand-drawn retro sci-fi, analog monitors/controls, simplified 2D figures; **not** photorealism, pixel-art-only or free-roaming 3D. User responded well to prior stylized crew badge and surveillance room images, but these are visual *explorations*, not a fixed style guide.
- Prefer static surveillance stills, room details and physical traces over full video and long text dialogue.
- Early structure: free exploration within unlocked rooms, gradual unlocking of station sectors to give directional pacing.
- Core loop: inspect → connect evidence → assign person/identity/fate → validate/reveal → revisit.
- Validation: player fills portrait, role/identity, name and fate per crew member. Every **three correct complete crew-member records** are confirmed and locked together; **how the final one or two of 13 are handled is still OPEN**.
- In-game AI: **generates a contextual hint** from filtered current state; a separate validator checks it. This **replaces** an earlier idea where the AI merely selected from authored hints. The baseline has no hint system: players inspect evidence and deduce answers independently. No scripted hint decision tree is planned. If agent output fails validation or times out, show only a neutral hint-unavailable status and let play continue without a hint. Do not silently revert to prewritten-hint-selection as the primary agent.
- No chatty NPC agent, no generated canonical clues or hidden answer changes; fair inference and answer checking must remain deterministic.
- Design pillars: Evidence-Based Deduction; Environmental Storytelling; Morality Under Pressure. "Human Mystery" was rejected as too vague.
- Envisioned full game: **6–8 rooms, 13 identities, 1–2 hours**. Proposed **G2** micro-prototype: **1–2 rooms, 3–4 identities, 10–15 minutes**, around 5–8 clues. Do **not** confuse prototype scope with final production scope.
- A secret '13th member' was brainstormed as an example but **has not been chosen as the canonical plot**. Do not present it as settled.

## Accepted data and hint architecture

- Read `DATA_ARCHITECTURE.md` with the three working documents. This is an accepted G1 direction, not implemented behavior; class names, paths and storage choices remain revisable.
- Unity ScriptableObjects define authored rooms, evidence, crew truth, conditions and deduction relationships. Separate plain C# progress objects hold visits, discoveries, guesses, confirmations, events and hint history, linked by stable IDs. Do not write player progress into original content assets. JSON is a save/transport format, not the runtime world model.
- Deterministic condition checks handle access and evidence availability. Distinguish these enforced dependencies from deduction-support relations; do not silently require an authored clue order for answer validation. Check deadlocks and explicitly choose permanent versus reversible unlock semantics.
- Game-side code can read full puzzle definitions to build eligible candidates; the model receives only safe target labels, permitted comparison focus, discovered observations and game-confirmed identities. Strip internal deduction labels and hidden conclusions. Unconfirmed guesses never carry correctness feedback. The agent selects a candidate and generates original text, rather than selecting a prewritten hint.
- Candidate filtering uses generic rules and a small authored relationship set, not a complete branch tree. The baseline remains no-hint. No useful candidate, abstention, invalid/stale output or the four-second total deadline yields only a neutral unavailable status. Retries and checks share the same deadline and spending cap.
- Local build truth is private relative to the model request, not protected against determined client inspection. API credentials stay out of browser files and source control.
- Production role allocation is confirmed for G1; executable role setup and role-use evidence remain pending. A runnable extension needs handlers, schemas, instructions and tests, with syllabus manifest fields still to verify.

## Inspirations and creative constraints

- Mechanics: *Return of the Obra Dinn* (identities/fates deduced from clues); *Rusty Lake* (fixed-view environmental investigation).
- Story/mood: *The Thing*, *Moon*, *Solaris*, *Alien*, *Sunshine*, *Aniara*; draw from isolation and moral choices, not exact plots.
- Visual references: *The Time Masters* (1982), *Ulysses 31* (1981), *Fantastic Planet* (1973), *Space: 1999* (1975), *The Dig* (1995), *Space Quest III* (1989). Preferred blend: vintage illustrated space-fiction, simple contours, analog tech, sparse shadow, flat color. No direct copyrighted assets without clearance.
- The GDD now records the student’s comparison of three concepts across AI-assisted art feasibility, story workload/completeness, and interest/distinctiveness. The station was chosen after generated retro 2D explorations reduced art concerns, with isolation/moral choices providing an appealing narrative framework. Do not treat these judgments as playtest findings.
- Other settings explored before settling on space: **Dream of the Red Chamber** (social hierarchy and erasure from records) and **theater** (real actor vs staged-role identities). They are *alternatives*, not combined with the station theme. Survival instinct specifically applies to the space scenario.

- PROJECT_PLAN.md Section 4.1 expands slide 10 of the student’s November 2026 pitch PDF into the six-dimension Risk Profile: Medium IP/Concept, Audience and Team; High Technology, Genre/Mechanics and Timeline. Ratings remain initial judgments with mitigations and review points, not measured results.

## Current G1 deliverables

- A 3–5 minute recorded concept pitch with deck; G1 post due **Nov 15, 2026, 11:59 p.m.**, in-class gate review Nov 16, decision by Nov 17; two peer replies due Nov 19.
- Repository links to Initial GDD, Initial Configuration Document, Initial Project Plan; identify open questions and production agent role coverage.
- GDF terminology: student is Executive Producer + Creative Director; instructor approves gates; **production agents** must be distinguished from **in-game agent**.
- G1 requests approval for *prototype investigation*, not commitment to finish all 13 identities. Scope locks at G3.
- The student supplied the course schedule: Nov 23 real model/session-isolation/forced-timeout checkpoint; Nov 28 first-playable recording; Nov 30 combined G2/G3; Dec 5 Gold recording; Dec 7 G4; Dec 14 G5; Dec 17–23 Finals capstone. Exact Saturday submission times and Finals slot are not supplied. Dec 2 is an additional student-reported presentation, format/duration unconfirmed.
- PROJECT_PLAN.md Sections 3.1–3.2 propose work windows, reserve and scope cuts. Available hours are not confirmed: estimated Nov 16–28 demand is 33–47 hours including reserve; re-estimate at Nov 23. Default scheduling proposal is a one-room/three-person case before optional expansion, not a G3 lock or a promise of all 13 by Gold.
- G1_PITCH_NOTES.md is a reviewable speaking draft with illustrative AI value, student decisions, reference transfers and recording checks. Actual recording length, remote submission and peer replies are not verified. Configuration documents why four seconds is an initial interaction budget, and Plan Section 5 specifies proposed Hold corrections; instructor conditions take precedence.

## Coding assistant instructions

1. Read `docs/GAME_DESIGN_DOCUMENT.md`, `docs/CONFIGURATION.md`, `docs/PROJECT_PLAN.md` before proposing implementations.
2. Before coding, identify unresolved decisions and propose small reversible choices; do not silently turn open questions into canon.
3. Keep truth state private; create an explicit filter for model-visible state; never pass undiscovered facts or answer tables to the model.
4. Treat AI text as unsafe until validated; semantic leakage is not reliably prevented by JSON/schema checks alone. Build adversarial tests and a neutral hint-unavailable fallback; do not add a scripted hint system.
5. Preserve the deterministic no-hint baseline for the AI hypothesis test; distinguish observed test results from intentions.
6. Consult course syllabus for the required **executable extension manifest** rather than guessing its fields.
7. Work only on the student's approved branch/project directory and request approval before destructive Git actions or publishing.
