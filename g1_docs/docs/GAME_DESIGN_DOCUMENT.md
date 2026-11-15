# Initial Game Design Document — The Final Quest

**Status:** INITIAL / G1 proposal — November 14, 2026  
**Accountable owner:** Student (Creative Director / Design Lead)  
**Evidence level:** Design proposal only. No playable implementation or playtest is claimed.

## 1. High concept and the X

**Genre:** Single-player narrative deduction and environmental investigation.  
**Setting:** A secluded retro-science-fiction space station or spacecraft after a crisis.  
**The X:** *Investigate a damaged, isolated space station, connect visual traces, and reconstruct the identities and fates of its crew—gradually uncovering how people acted under isolation and survival pressure.*

The game is inspired by identity-filling deduction experiences, but aims to tell its story primarily through spaces, objects, surveillance stills, and contradictions rather than long dialogue or prose documents.

### Platform and local delivery

The game will be developed in Unity 2D and delivered as a Web build for desktop browsers. Players obtain the prebuilt Web files and launch a local HTTP server, then play at a localhost URL on their own computer. Playing does not require the Unity Editor; modifying and rebuilding the Unity source does. The GitHub project will provide source, access to a matching Web build, and local launch instructions. Local-server prerequisites and a convenient launch script remain to be specified and tested.

No paid website hosting is planned for the initial delivery. Public website hosting is a future consideration. The no-hint baseline does not require an AI service. Agent-enabled play requires internet access and a configured backend that keeps API credentials outside browser-delivered files; the backend launch and credential setup remain open questions.

### Concepts explored and selection rationale

The student considered three settings for an identity-deduction game, comparing **art feasibility, story completeness, and interest/distinctiveness**. Art production is expected to rely primarily on AI-generated imagery with manual correction. The judgments below record the student's creative and production reasoning, not audience research or comparative playtest results.

| Concept | Art feasibility | Story completeness and narrative workload | Interest / distinctiveness |
|---|---|---|---|
| **Dream of the Red Chamber** | High difficulty: the text's detailed descriptions create specific visual requirements that generated images may not reliably follow. Inaccurate costume, object or setting details are especially problematic when the image must function as evidence. | An existing, rich and complete story offers a foundation, although adapting it into a fair clue structure would still require design work. | The student finds the story interesting and thematically deep, with a strong cultural identity that could distinguish the game. The same specificity creates an English-language comprehension challenge for names, titles and social positions. |
| **Theater** | Relatively manageable: contained theatrical spaces offer a simpler visual production direction. This is an initial assessment, not a tested asset pipeline. | Requires an original outer story about real events and an inner story for the play being performed. Making both coherent and distinguishing staged roles from real identities creates substantial narrative workload. | The actor/role distinction offers a deduction device, but the student finds the current setting comparatively familiar and less compelling. This judgment concerns the explored concept, not theater games generally. |
| **Space station** | Initially appeared demanding, but generated visual explorations suggested a viable fit with flat-color retro 2D science fiction. The concept can use illustrated rooms and analog interfaces without modern 3D realism. Consistency and clue precision still require manual review. | Requires an original incident, cast and timeline. Science-fiction references provide thematic inspiration, while isolation and survival pressure offer a framework for stories about motives and moral choices; they do not supply a finished plot. | The student finds human behavior under pressure compelling and the combination of a station mystery with retro illustrated visuals appealing and distinctive. Player response remains to be tested. |

**Selection:** The student selected the space-station direction for its balance of achievable visual style, a workable framework for an original human-centered story, and personal creative interest. The generated image explorations reduced the initial concern about art feasibility; they did not verify consistent production assets or readable visual clues. Dream of the Red Chamber and theater remain explored alternatives, not additional content in the station game. Exact plot and cast are still open.

## 2. Player and motivation

**Target player:** Players who enjoy close observation, logical deduction, atmospheric mystery, and environmental storytelling (e.g., *Return of the Obra Dinn* and *Rusty Lake*).  
**Motivation hypothesis:** Curiosity about *who these people were, what happened, and why they acted as they did.*  
**Observable playtest behavior:** Players compare clues across rooms, revisit scenes with new interpretations, revise manifest entries, and independently explain deductions using evidence.

## 3. Design pillars

1. **Evidence-Based Deduction** — Identities and fates must be inferable from fair, cross-referenced evidence, not trial-and-error guessing.
2. **Environmental Storytelling** — Most information comes from visual scenes, object details, spatial relationships, and still images; text remains concise.
3. **Morality Under Pressure** — Isolation, loneliness, and survival crises expose conflicting motives and morally complicated choices.

These pillars are project-specific design priorities, not a course-mandated three-part taxonomy.

## 4. Core loop

1. **Inspect:** Choose an accessible room, surveillance still, or object; discover observable evidence.
2. **Connect:** Compare new evidence with existing notes and crew records; formulate hypotheses.
3. **Identify:** Assign a portrait/visual identification, identity or role, name, and fate to a crew member in the interactive manifest.
4. **Validate and reveal:** Correct entries are confirmed in groups of three, locking those records and providing progress feedback. Progress and other investigation actions may reveal new leads or sectors.
5. **Revisit:** Interpret old scenes differently and investigate the next uncertainty.

**Clarification:** The exact triggers for unlocking areas are not yet fixed and should not depend exclusively on the triple-confirmation mechanic without further design.

## 5. Primary mechanics and rules

### 5.1 Environmental inspection

- Fixed-view **2D / 2.5D** rooms with click/tap hotspots. No free-roaming 3D is planned.
- Visual evidence may include a badge, personal item, signs of damage, occupancy inconsistencies, or a **surveillance still** (not necessarily a full video).
- Accessible rooms are explored freely. New station sectors open in stages to give the early game a legible path.
- Every essential clue must have a discoverable source; the game does not rely on the AI agent to invent necessary evidence.

### 5.2 Interactive crew manifest

For each crew member the player assigns:
- **Portrait / visual identification** (which pictured person corresponds to the record)
- **Identity or role** (working label; e.g., crew position)
- **Name**
- **Fate / whereabouts**

**Validation:** When three complete crew-member records are correct, the system **confirms and locks that group of three**. A record counts as correct only when all required fields match author-defined truth. If at least three currently unconfirmed records are correct, lock three and give explicit confirmation. Incorrect or incomplete records remain editable. Repeat when another group of three is correct. This is designed to signal that earlier deductions were correct, without confirming every single entry immediately.

### 5.3 Exploration and progression

- Starting area: one contained station section (e.g., control/surveillance room).
- Access to other rooms follows station-system restoration, access permissions, or evidence-driven progression.
- Within an unlocked section, order of inspection is player-controlled.
- Identity confirmation should recontextualize events; it does not need to be the only unlock key.

**OPEN QUESTION:** Exact progression graph, starting room, unlock dependencies, map/navigation UI.

### 5.4 Adaptive hint agent

When a player requests help (or via a later-tested trigger), a model reads **filtered session state** and **writes a contextual directional hint** in natural language. Game-side rules first build eligible investigation targets and discovered-evidence comparisons from authored relationships and player progress. The model chooses among these safe candidates and writes original text without seeing hidden conclusions. A separate validator evaluates whether the proposed hint is appropriate and still valid before display. See `CONFIGURATION.md` for boundaries and fallback.

The agent does **not** create underlying clues, change canonical identities, validate manifest answers, or determine progression. The baseline has no hint system: players must connect evidence and deduce answers independently. Both conditions use the same authored clues, progression and deterministic manifest validation. No scripted hint decision tree is planned. If the agent times out or its output is rejected, show a neutral hint-unavailable status and continue without a hint; do not provide a substitute gameplay hint.

### 5.5 Player dynamics

Players gather evidence in a self-directed order within accessible rooms, compare visual details across sources, and revise competing explanations in the manifest. Confirmation in groups of three delays certainty and encourages cross-checking several crew records before committing to an interpretation. Revisiting a familiar scene with a new hypothesis should reveal the significance of details already present. The evidence must support independent deduction in the no-hint baseline; agent hints provide optional direction without replacing the reasoning.

These are intended behaviors to investigate in playtests, not observed results.

### 5.6 Data and dependency structure

Content definitions use Unity ScriptableObjects; separate C# progress objects record discoveries, visits, manifest hypotheses, confirmations and completed events. Stable IDs connect definitions and progress. UI interactions submit actions through a deterministic controller. JSON snapshots support persistence and filtered backend communication; browser storage details remain open.

Access conditions and evidence-availability conditions are game-enforced dependencies. Deduction-support relationships describe how clues support conclusions and help produce safe hint candidates; they do not automatically impose a required discovery order or restrict manifest submissions. A discovered clue does not establish player comprehension. Generic condition checks and a small authored relationship set replace a full hint decision tree. See [Data and Hint Architecture](DATA_ARCHITECTURE.md) for the accepted high-level structure, examples and unresolved implementation choices.

## 6. Narrative and content

**Themes:** Isolation, uncertainty, human motivation, survival pressure, and contested identity.  
**Story delivery:** Primarily visual environmental evidence, sparse records, static surveillance captures, and the player's growing crew manifest.

**OPEN QUESTION — Narrative:** Exact incident, characters, relationships, timeline, final revelation and ending. A missing/unlisted crew member was explored as **one possible example**, not a committed plot twist. Avoid treating “the thirteenth member was secret” as canonical until chosen.

## 7. Visual and audio direction

**Intended player experience:** The deserted station should evoke loneliness, unease, and curiosity about the people who occupied it. Discovering connections should create moments of clarity and earned satisfaction. Reconstructing conflicting motives should invite empathy and moral uncertainty, even as the factual identities and fates become clearer. The atmosphere supports careful observation without a gameplay countdown.

**Visual target:** Hand-drawn 2D retro space-fiction with flat/matte color regions, visible contours, simplified faces, restrained shadows, physical buttons/CRT monitors and analog interfaces. Avoid photorealistic faces, glossy high-tech 3D, and pure pixel art. Fixed-room compositions support clickable hotspots. Concept samples have been explored, but final art assets/pipeline are not approved.

**Visual workflow:** AI-assisted concept assets, followed by manual corrections for consistent room architecture, identity readability, clue placement, exact UI text and accessibility.

**OPEN QUESTION — Audio:** Minimal ambient hum, alarms, equipment clicks, and subtle sound cues; platform and implementation unselected. No full-motion surveillance video in the initial scope.

## 8. UI, controls and feedback

**Controls:** Mouse click/hover for hotspots; inspect/zoom; switch rooms; open crew manifest; edit fields; request hints in the agent-enabled condition only. Keyboard accessibility and touch support are **OPEN QUESTIONS**.

**Feedback:** Highlight accessible hotspots without revealing solutions; distinguish collected vs uncollected evidence; show completed triple-lock confirmations clearly; failed validation should not reveal which hidden field is wrong. Provide a predictable indication of progress and accessible text alternatives to crucial visual distinctions.

## 9. Scoring, win/failure, and edge cases

- **Scoring:** No numerical score, with correct manifest reconstruction and narrative understanding serving as progress.
- **Win:** Complete the required crew identities/fates and reach the final interpretation of the station event.
- **Loss:** No hard failure state or time pressure; incorrect records remain editable. The survival crisis is a **story theme**, not a player survival-management mechanic.
- **Edge cases:** Guessing/brute force; final records not forming a group of three; image-identification ambiguity; mutually inconsistent clues; blocked progression; hint leakage; model timeout/offline; unclear hotspots.
- **Balance:** Vary clue difficulty and cross-room dependencies, ensure no required inference depends on tiny visual differences or ambiguous AI-generated images. Test a micro-case with an external player.

## 10. Scope and exclusions

| | Envisioned full game (aspirational, not G3 scope lock) | Proposed G2 prototype (to test, not a promise of a finished chapter) |
|---|---|---|
| Space | **6–8 rooms** | **1–2 rooms** |
| People | **13 identities** | **3–4 identities** |
| Duration | **1–2 hours** | **10–15 minutes** |
| Content | Complete human-centered station mystery | One fair, comprehensible deduction micro-case |
| Mechanics | Visual inspection, manifest, staged sectors, contextual hints | Core inspect→deduce→submit→feedback loop, no-hint baseline + bounded hint agent |

**Explicit exclusions (current):** Free-roam 3D; full surveillance videos; open-ended NPC conversations; model-generated canonical story facts; real-time autonomous NPC simulation; extensive text exposition.

**First cuts if behind schedule:** Reduce room count, optional side trails, portraits and animation; simplify the agent to a tightly constrained hint mode. Preserve one valid inference loop and a testable agent-versus-no-hint comparison. If the agent must be disabled, retain the playable no-hint baseline and report the comparison as incomplete. Material scope changes go back through the course approval process.

## 11. References and attribution

### Specific design transfers

The following are design analyses and proposed adaptations, not claims that the student has completed or personally playtested the reference games. Official pages/media provide reference material; the adaptation rationale belongs to this project.

| Reference and source | Specific mechanic / presentation feature | Borrowed principle and change in The Final Quest | Reuse boundary |
|---|---|---|---|
| [Return of the Obra Dinn — official site/media](https://obradinn.com/) and [developer/publisher Steam page](https://store.steampowered.com/app/653530/Return_of_the_Obra_Dinn/) | Exploration and logical deduction reconstruct what happened aboard an apparently deserted ship; identity/fate recording turns interpretations into explicit answers. | Use an editable crew manifest and comparisons between people, records and scene details. Change the setting to an original station, use fixed illustrated views and surveillance stills, and implement the project's own role/name/portrait/fate records and group confirmation. Do not reproduce its scenes, supernatural investigation device, dialogue or visual rendering. | Reference links are attribution, not a license. No code, music, images, UI artwork or dialogue is licensed for incorporation by this document. |
| [Cube Escape Collection — official page, screenshots and linked walkthrough](https://www.rustylake.com/room-escape-games/cube-escape-collection.html) | A point-and-click investigation organized around room views and inspection of objects/details. | Use stable room compositions, clickable hotspots and close-up inspection so clues can be revisited. Change the deduction focus to crew identities and relationships, with staged station sectors and an original analog sci-fi interface. Do not copy a room layout, object combination or puzzle solution. | Study the interaction/presentation pattern; use original scenes and assets. The linked official media remains third-party material and is not cleared for in-game reuse. |

The mechanism of asking the player to externalize a hypothesis in a manifest is especially relevant: it makes revisions observable and creates deterministic feedback without making the AI the judge. Room-based inspection supports the student's plan to lay out clue-bearing images and UI directly in Unity. These are reasons for the adaptations, not evidence that they already work in this project.

### Additional thematic and visual references

- *Return of the Obra Dinn* (2018): filling identities/fates through cross-referenced scene evidence. **Borrow design principle, not assets, text, code or distinctive scene reproduction.**
- *Rusty Lake / Cube Escape*: fixed-view inspection and atmosphere. **Borrow interaction pattern; use original visual assets.**
- *The Thing* (1982): isolation and mistrust. **Theme reference only.**
- *Moon* (2009): personal identity and institutional secrecy. **Theme reference only.**
- *Solaris* (1972): memory, identity and isolation. **Theme reference only.**
- *The Time Masters* (1982), *Space: 1999* (1975): retro sci-fi silhouettes, analog control-room vocabulary and simplified form. **Visual references only; no asset reuse implied.**

**Asset-use policy:** No direct third-party asset or code reuse is selected here. If a font, sound, image or code package is later incorporated, record its source, exact license/terms and required credit before release. Generated assets also require source/provider terms and manual consistency checks. Any reference screenshots used in a pitch need clear attribution and an appropriate use basis; do not treat them as game assets. Specific reference mechanisms and official source links are above; optional additional scene examples remain future research.

## 12. Unresolved decisions, in priority order

1. **Mystery:** Main incident, cast, motives, and fair clue graph.
2. **Validation:** Exact “three correct → lock” trigger and handling of the 13th record.
3. **Hints:** Trigger (player request vs automatic), output format, validator policy, actual model.
4. **Technical platform:** Unity version, local-server prerequisites and launcher, Web build distribution, backend setup, and asset workflow.
5. **G2 design:** Initial 1–2 rooms, specific 3–4 person case, accepted evidence count and playtest success criteria.
6. **Final UX:** Text density, manifest arrangement, navigation accessibility, audio, ending and optional failure modes.

## 13. What has been tested?

**No gameplay implementation, benchmark, or external playtest is asserted by this Initial GDD.** All quantitative scopes are provisional estimates to be revisited after G2 evidence and at G3 scope lock.
