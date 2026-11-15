# Data and Hint Architecture — The Final Quest

**Status:** Accepted G1 architecture direction; not implemented or tested. Names and paths below are illustrative. Implementation details may change after prototype evidence.

## 1. Separation of responsibilities

| Layer | Planned structure | Responsibility |
|---|---|---|
| Authored content | Unity ScriptableObject assets | Define rooms, evidence, crew truth records, conditions, deduction relationships and approved hint metadata. Treat authored assets as read-only during play. |
| Player progress | Plain C# classes with stable content IDs | Track this session's discoveries, visits, manifest hypotheses, confirmations, events and hint history. |
| Rule evaluation | C# controller/services | Check conditions, accept actions, update progress and deterministically validate manifest records. |
| Presentation | Scene GameObjects, MonoBehaviours and UI components | Reference content, display current state and submit player actions to the controller. |
| Persistence | Serializable progress snapshot converted to JSON | Save/load player progress; browser storage, migrations and recovery behavior remain open. |
| Agent boundary | Explicit context/proposal data objects serialized as JSON | Export only authorized observations, confirmed identities and safe hint candidates; validate all output. |

ScriptableObjects are Inspector-editable Unity assets shared by reference. They hold content rather than player save data. They can be changed in memory, but changing a runtime value is not an automatic persistent save in a deployed build. Separate progress makes new games, replay and save/load independent of authored assets.

Use stable IDs rather than scene object names or list positions for progress and cross-layer messages. Authored assets may reference other assets directly; export stable IDs for saves and backend requests. Lists/arrays are sufficient for G2 authoring and save records; runtime dictionaries or sets may provide lookup and membership checks. The serializer and collection conversion strategy remain implementation decisions. No graph database or custom node editor is planned.

## 2. Content definitions and player state

| Entity | Authored definition | Player progress |
|---|---|---|
| Room | ID, scene/background reference, hotspots, entry conditions, safe player-facing label | Visited state; persistent unlock event only if required by the rule |
| Evidence | ID, room/hotspot reference, observable text and image, availability conditions | Discovered state; detail-viewed state only if inspection has a distinct second step |
| Crew | ID, visual assets, canonical name/role/fate and other required fields | Editable manifest selections and confirmation/lock state |
| Progression event | ID and conditions/effects, such as power restoration | Completed event/flag IDs |
| Deduction relation | Evidence groups supporting a particular inference; safe comparison focus | No automatic claim that the player understood the inference |
| Hint target | ID, safe visible label, recommendation conditions and allowed specificity | Delivered candidate IDs/text, recent actions and request outcomes |

A correct but not yet group-confirmed crew record remains unconfirmed. Never export correctness of individual unconfirmed guesses. Discovering evidence records an interaction, not comprehension. Accessible and visited rooms are different states; available and discovered evidence are different states.

Example: an authored evidence asset has ID `E_PHOTO`, room `R_CONTROL`, an image and an observation. A player's progress separately records `E_PHOTO` as discovered. A hotspot submits `InspectEvidence(E_PHOTO)`; the controller checks availability, updates progress and asks the UI to display the authored observation. The hotspot does not modify the content asset.

## 3. Conditions and dependency relationships

Distinguish three kinds of relationships:

1. **Access dependency:** A condition controls entering a room.
2. **Evidence availability dependency:** A condition controls inspecting evidence, such as restoring power before viewing a monitor.
3. **Deduction support:** Evidence supports a conclusion. This is design and hint metadata, not automatically a prerequisite for submitting an answer.

Start with simple ALL/ANY condition groups and a small set of checks: `EvidenceDiscovered(id)`, `FlagIsSet(id)`, `CrewConfirmed(id)` and `ConfirmedCrewCountAtLeast(count)`. Avoid a general-purpose logic editor in G2. Exact types and Inspector layout remain open.

Illustrative, noncanonical example:

```text
R_MEDICAL entry requires ALL:
    FlagIsSet(POWER_RESTORED)
    EvidenceDiscovered(E_ACCESS_PASS)
```

Compute current accessibility from definitions plus progress when the rule is reversible. If an unlock must remain permanent even after a prerequisite changes, record an explicit completed unlock event. Do not maintain redundant computed and saved flags without a defined source of truth.

A deduction may require several clues together, or allow alternative sufficient evidence groups. Represent these as small relationship records rather than assuming every inference is one simple edge. Do not automatically require the intended clue order for manifest validation. Check access dependencies for deadlocks and unreachable required evidence; check deduction relationships separately for logical sufficiency and ambiguity.

## 4. Hint candidates without a full decision tree

The game-side candidate builder can inspect authored truth, dependency relationships and player progress. The generative model cannot. The builder produces only permitted actions and safe comparisons:

- **Inspect target:** reachable, approved for recommendation, and not yet inspected. Export its target ID and safe visible label, not the evidence hidden there.
- **Compare evidence:** all required observations discovered, the related record not confirmed, and a reviewed comparison focus is available. Export observations and focus, not the conclusion or internal deduction label.
- **Revisit evidence:** discovered and relevant to an unresolved deduction, with repetition limits.

The full relationship might say `E_PHOTO + E_DUTY_RECORD supports D_CREW_02_ROLE`. The model receives only the permitted comparison of `E_PHOTO` and `E_DUTY_RECORD`, their discovered observations, and an approved focus such as visible uniform symbols. Internal labels and hidden answers stay outside the request. All examples are illustrative, not canonical plot facts.

Candidate metadata itself can reveal direction: recommending a visible console is different from revealing a secret compartment. The student reviews safe labels, comparison focus and recommendation conditions. No candidate may expose individual guess correctness. If useful safe candidates cannot be produced, return no hint rather than fabricate one.

The agent chooses among eligible candidates using discovered context, recent actions and hint history, then writes original directional text. This is bounded generative assistance, not prewritten-hint selection. Generic eligibility rules and a small authored relation set replace a hand-written branch for every possible player state. Some puzzle-logic authoring remains necessary. The no-hint baseline does not deliver candidates or hints.

## 5. Runtime flow and privacy

1. A UI/hotspot submits an action to the controller.
2. The controller checks authored conditions against player progress.
3. Accepted actions update progress; deterministic validation handles group confirmation.
4. The UI refreshes and the save layer may persist a snapshot.
5. On a hint request, build candidates and explicitly filter a separate model-visible snapshot.
6. The credential-protecting backend calls the model; the validator checks the proposal against the candidate snapshot and current state before display.
7. On no candidate, abstention, invalid output, stale state or the four-second total deadline, show the neutral unavailable status and continue investigation. Discard late output.

A request should identify its progress snapshot so a response can be rejected if relevant state changes. Exact request/version fields remain open. UI remains usable while waiting. Never serialize all authored assets or all progress directly into a model request. Model-visible privacy is an information boundary, not a promise that a local game build prevents a determined player from inspecting bundled answers. API credentials remain outside both the browser build and source control.

## 6. Prototype checks and remaining choices

Check unique IDs, valid references, new-game reset, save/load equivalence, condition evaluation, permanent unlock semantics, deadlocks, three-record confirmation, candidate eligibility, safe-label leakage, abstention, stale replies, timeouts and no-hint baseline isolation. Deterministic checks establish rule integrity; external player observation establishes whether evidence and hints are understandable and useful.

Still open: Unity version, exact asset/class layout, serialization/storage, backend language and placement, local launcher, candidate ranking, prompt/output limits, cooldown, complete no-hint schema, validation thresholds, and the final remainder of 13 records. No implementation or measured result is claimed.

## Technical references

- [Unity ScriptableObject documentation](https://docs.unity3d.com/6000.1/Documentation/Manual/class-ScriptableObject.html): asset-based data containers and deployed-build persistence limitations.
- [Unity JsonUtility documentation](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/jsonutility): serialization of state objects for saving and loading.
