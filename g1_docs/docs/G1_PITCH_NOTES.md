# G1 Pitch Notes — The Final Quest

**Status:** Producer draft for student review, not a recorded presentation. All implementation, costs and tests below are planned unless explicitly stated otherwise. The current no-hint baseline deliberately differs from the rubric's scripted-baseline wording; do not obscure that distinction.

## 1. Speaking draft

Aim for approximately 4–5 minutes, subject to timed rehearsal. Section timings are suggestions, not evidence of recording duration. Display the current Configuration systems diagram and Project Plan Risk Profile while speaking. Do not read the full supporting tables aloud.

### Opening: the X and player (about 35 seconds)

The Final Quest asks you to investigate a damaged, isolated space station, connect visual traces, and reconstruct crew identities and fates, gradually uncovering what people chose under survival pressure.

It is for players who enjoy environmental deduction. My motivation hypothesis is curiosity about these people. I will look for players revisiting scenes, comparing conflicting observations, revising records, and explaining deductions from evidence. None of that has been playtested yet.

### Creative choices and references (about 50 seconds)

My pillars are Evidence-Based Deduction, Environmental Storytelling, and Morality Under Pressure.

I considered Dream of the Red Chamber: its rich existing story is appealing, but precise AI-generated art and English names and titles create difficulties. Theater offers simpler art, but requires both a performed story and a real-world mystery; I found that direction less compelling. Retro 2D station image explorations made the space setting look more feasible, while isolation supports the human story I want.

Obra Dinn informs explicit identity and fate reconstruction. Cube Escape informs room-based inspection. I am adapting those principles into original station scenes, not reusing their assets or plots.

### Loop and scope (about 35 seconds)

The player inspects a room and receives visual evidence, compares it, and enters a hypothesis in the crew manifest. Three complete correct records are confirmed together. That feedback changes the interpretation of scenes and motivates the next investigation.

For G2 I propose starting with one room, three identities and five to eight clues, adding a second room only if feasible. The larger thirteen-person game is an aspiration, not the scope commitment. I exclude free-roaming 3D and full surveillance video, and cut optional rooms and visual polish first.

### AI contribution and system boundary (about 65 seconds)

The baseline has no hint system: the player must independently notice connections. It cannot offer a contextual redirection when someone overlooks a detail.

Here is an illustrative situation, not an implemented puzzle: the player has found a photo and a symbol record but keeps revisiting unrelated evidence. The agent could suggest comparing the sleeve markings with that record. It must not name the person or complete the inference.

Game-side rules identify safe comparison candidates and accessible investigation targets. The model selects a candidate and writes original wording from discovered observations, confirmed identities and hint history. It never receives hidden answers or undiscovered clue content. The controller owns progress, deterministic code checks identities, and a separate validator rejects unsafe hints.

My hypothesis is that this assistance reduces unproductive stalls without reducing autonomy or discovery satisfaction. I will observe at least one external player and log stalls, completion, hint usefulness, spoilers, latency and cost. Small-sample findings will be exploratory; replaying the same mystery is not an independent comparison.

### Feasibility and decision (about 70 seconds)

I chose Unity because I know its UI tools and want direct control of layout. The assistant recommended separating content from progress and filtering safe hint candidates; I accepted that direction. I retain creative and production decisions as Executive Producer and Creative Director. The instructor approves gates.

The six risk dimensions are Medium for IP/Concept, Audience and Team, and High for Technology, Genre/Mechanics and Timeline. The High risks share one dependency: an unproven small case. I will verify the clue chain, local Web build and bounded model path early, then protect time for player observation.

The initial hint deadline is four seconds to keep help responsive; it is not a measured optimum. On failure, play continues without a hint. Prototype estimates are five to ten calls and seven-tenths to 1.4 cents per session, using explicitly hypothetical token prices; the spending cap is five cents. These need live validation.

I request approval to prototype this micro-case, deterministic confirmation and bounded hint agent. If held, I will provide a clearer inference map, narrower schedule or explicit interface and safety cases, according to the instructor's conditions. The next technical checkpoint is November 23, with the first playable recording November 28.

## 2. AI comparison and limits for discussion

The baseline is the same authored deterministic game with hints disabled. It supplies no tailored investigation advice. The agent adds candidate selection, timing/repetition awareness and generated directional wording; it does not add evidence, solve the case or judge truth. If a player has insufficient discovered information, the agent may suggest only an approved accessible target. If no useful safe candidate exists, it must abstain.

This test compares access to bounded AI hints with independent investigation. It does not establish that generation outperforms a well-authored scripted hint system. A scripted system could also direct attention if built; the current baseline lacks that feature by scope choice, not because scripting is inherently unable to provide it. Retain this distinction if asked about the rubric wording.

## 3. Student decisions and assistant recommendations

| Topic | Student decision / rationale | Assistant contribution / status |
|---|---|---|
| Setting | Choose the station after comparing art, story workload and distinctiveness | Organize the comparison and document risks; do not choose canonical plot facts |
| Engine | Use Unity for familiar UI editing and direct layout control | Explain Web export/local delivery and propose an early technical spike |
| Delivery | Start with localhost; defer paid website hosting | Prepare a build/launcher/backend plan; implementation pending |
| Baseline | Omit scripted hints to reduce implementation and authoring burden | Define the no-hint comparison and flag the rubric difference |
| Architecture | Accept content/progress separation and safe candidate-based generation | Propose data layers, condition checks and validation; implementation details remain revisable |
| Schedule | Course dates supplied; Dec 2 presentation reported; available hours not confirmed | Draft estimated work windows, cuts and reserve for student review |

## 4. Recording and submission checks still to perform

- Update the older PDF before recording: use The Final Quest, current pillars and candidate/filter diagram. Do not present the secret thirteenth member as a chosen plot or player-selected hint levels as an approved feature.
- Show the six-dimension Risk Profile and systems diagram. Keep the details in linked documents rather than overcrowding slides.
- Time an actual rehearsal and recording to 3–5 minutes. Word-count estimates do not verify compliance. Trim reference examples before removing the boundary, test or decision request.
- Verify remote repository links after commit/publication. No remote submission is claimed by these notes. Do not commit a video file; provide the permitted recording link.
- Write two specific, useful Braintrust replies by Nov 19 after reviewing the actual peer projects. Do not invent replies before viewing them.
- The Dec 2 presentation format/duration and Finals slot remain to be confirmed; this G1 speaking draft is not assumed to satisfy them.

## 5. Supporting evidence

- [GDD: concept comparison, loop and sourced references](GAME_DESIGN_DOCUMENT.md)
- [Configuration: diagram, prompt, budgets and boundaries](CONFIGURATION.md)
- [Project Plan: dates, workload, six-dimension Risk Profile and Hold corrections](PROJECT_PLAN.md)
- [Data and Hint Architecture](DATA_ARCHITECTURE.md)
