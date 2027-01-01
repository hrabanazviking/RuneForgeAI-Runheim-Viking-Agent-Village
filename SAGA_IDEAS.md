# Sága's repository improvement ideas

Sága | RuneForgeAI Research Skald

Cumulative daily proposals for this repository only. Source pins indicate the reviewed historical revision where recorded, not the current implementation. These are proposed changes and checks, not evidence that tests ran or changes were made. Empty lists mean no qualifying proposal in that review.


## 2026-12-16

Head `0ea44755`; scope: README design; advertised traits source not found at sampled path.

1. The three faces: give shared data updates a single fixture and describe expected visible changes for each view; test parity after a synthetic update.
2. The cast: validate asset references and descriptive alternatives from a small manifest; check a deliberately missing portrait.


## 2026-12-17

Historical source pin not recorded in surviving report.

1. Three faces: add a table of which view owns each operation; check every documented operation has one primary entry point.
2. The village: write a fictional observation timeline to clarify resident/observer boundaries; use it later as a demo acceptance fixture.
3. The cast: distinguish stable character identifiers from changing display names in the docs; check sample links against the index after renames.
4. Why / research: give each explicit hypothesis an observable success criterion and one negative control; review whether both are feasible in the documented demo.
5. Laws: mark each rule implemented, planned or human-enforced with evidence links; validate links on docs builds.


## 2026-12-18

Historical source pin not recorded in surviving report.

1. README.md repository layout: add a runnable-versus-design-only label for each listed artifact and verify paths during release.
2. README.md what Rúnheim watches: publish a privacy-neutral demo dataset with one missing observation and explain how the views represent it.
3. README.md three faces: define separate accessibility acceptance checks for the three views, then evaluate the fictional demo by keyboard.
4. README.md cast: add a fictional profile template without personal data; check that readers can distinguish proposed and demonstrated roles.


## 2026-12-19

Default branch `main` at [`0ea447559873`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/0ea447559873e8fc74c1fffe5b5d018a49791eed); active.

1. Add a static coverage table mapping the three faces to checked-in demos so readers can distinguish demonstrated paths from concepts; confirm each linked demo resolves.


## 2026-12-20

Default branch `main` at [`0ea447559873`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/0ea447559873e8fc74c1fffe5b5d018a49791eed); active.

1. README Art Roster: generate the displayed portrait and painting counts from a checked-in manifest so the cast description follows additions; compare a synthetic manifest change to regenerated counts.
2. README “The village”: supplement relative hall descriptions with text alternatives to the map keyed to the travel-rule names; run a screen-reader check without the image.
3. README Repository layout: separate durable asset inputs from superseded sketches so someone replacing a portrait will not edit reference material; verify each category against a repository link check.


## 2026-12-21

Default branch `main` at [`0ea447559873`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/0ea447559873e8fc74c1fffe5b5d018a49791eed); active.

1. In docs/MIRROR.md’s snapshot actions, add a monotonic source revision to reject an older bridge copy received after a manual refresh; test swapped delivery using fictional snapshots.
2. In docs/VILLAGE_PLAN.md’s AgentEvent model, define the reducer outcome when a tool-end arrives without a matching start; test a synthetic source reconnect without inventing working time.
3. For docs/MIRROR.md’s dossier, specify a fixture-built metadata-only view and assert new field additions are excluded until explicitly mapped; verify text fields in fabricated source records never populate it.
4. In docs/MIRROR.md’s portrait fallback, define a stable tie rule and accessibility label for equally scored archetypes; reverse the candidate order and compare the chosen display.
5. In docs/VILLAGE_PLAN.md’s roster and map, test one frozen event snapshot through both render models, ensuring they show the same status and source rather than each inferring it differently.


## 2026-12-22

Default branch `main` at [`0ea447559873`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/0ea447559873e8fc74c1fffe5b5d018a49791eed); active.

1. In docs/MIRROR.md's clearsnapshot action contract, define whether an intentionally cleared view remains empty until explicit refresh or is automatically repopulated by the next scheduled bridge run; test a synthetic clear followed by a scheduled ingest.
2. In docs/VILLAGE_PLAN.md's three-face architecture, expose observation age separately from each view's render-clock update so a fluid animation cannot imply fresh source telemetry; compare the Live Hall and delayed Mirror with a frozen toy observation.
3. In docs/VILLAGE_PLAN.md's adapter table, define which field remains unknown when token-usage telemetry arrives without a denominator and distinguish that from an actual zero-context reading; check the two synthetic display cases.
4. In docs/MIRROR.md's refreshmirror action, distinguish a dispatched bridge request from a newly ingested snapshot in the response state; test a mock dispatch whose completion arrives later.


## 2026-12-23

Default branch `main` at [`0ea447559873`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/0ea447559873e8fc74c1fffe5b5d018a49791eed); active.

1. In docs/VILLAGE_PLAN.md's AgentState model, define orphan-child representation when the parent has not yet been observed, rather than creating an inferred parent record; test child-first and parent-later synthetic event order.
2. In docs/VILLAGE_PLAN.md's AgentEvent and AgentState contracts, explicitly describe identity composition across distinct source adapters, so equal native agent identifiers do not collapse independent entries; verify two fictional sources using the same local ID.
3. In docs/VILLAGE_PLAN.md's source adapter contract, add a distinction between the event's source timestamp and arrival order when a delayed event is accepted; replay a toy completion that arrives ahead of an older heartbeat.
4. In docs/VILLAGE_PLAN.md's place mapping table, include a fallback category for newly introduced tool names without implying the user or worker is idle; exercise a synthetic unknown tool and an explicit idle event.
5. In docs/VILLAGE_PLAN.md's Roster Panel design, define stable ordering for equal names and status during a scheduled snapshot refresh so visible positions do not flicker; verify repeated rendering of a shuffled fictional roster.


## 2026-12-24

Default branch `main` at [`0ea447559873`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/0ea447559873e8fc74c1fffe5b5d018a49791eed); active.

1. In docs/TRAVEL_RULES.md rule 1, define behavior if a waypoint graph is disconnected, preserving the last known place and reporting that no animation route was available; test a tiny map with an isolated anchor.
2. In docs/TRAVEL_RULES.md rules 2 and 7, specify deterministic queue arbitration when two families approach a narrow path from opposite ends; verify eventual arrival for all icons on a synthetic graph.
3. In docs/TRAVEL_RULES.md rule 5, specify how to coalesce repeated equivalent completion observations into one ceremonial visit rather than replaying it at every snapshot; check an unchanged completion repeated three times.
4. In docs/TRAVEL_RULES.md rules 6 and 8, define how a map-angle change during a walk projects the logical path onto the new view, maintaining destination consistency without inventing a new movement observation; test two coordinate layouts over the same graph.
5. In docs/TRAVEL_RULES.md rule 10, label decorative movement distinct from source-indicated movement for a reduced-motion preference, and use a fixture where all state updates remain visible while strolling is disabled.
6. In docs/MIRROR.md dossier view, specify which fields should display not-yet-observed rather than zero when the bridge delivers an incomplete agent record; verify a synthetic new arrival with no elapsed or token data.


## 2026-12-25

Default branch `main` at [`0ea447559873`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/0ea447559873e8fc74c1fffe5b5d018a49791eed); active.

1. In docs/MIRROR.md roster presentation, specify a distinct source-state badge for a stale snapshot versus a fresh observation of resting behavior, so decorative resting scenes are not mistaken for verified agent idleness; compare two synthetic statuses.
2. In docs/MIRROR.md portrait fallback, add an explicit model-independent text label when an image cannot load, preserving character identification without relying on portrait imagery; check a missing image fixture.
3. In docs/MIRROR.md dossier parent/children links, define the navigation result if a historical seat is no longer included in the latest source snapshot; verify a retained reference to an absent synthetic record.
4. In docs/MIRROR.md snapshot API, distinguish rejected schema-version mismatches from valid empty roster data, ensuring an incompatible bridge update does not clear a working view; mock an unsupported revision and a legitimate empty snapshot.
5. In docs/MIRROR.md newest-first timeline, specify stable tie ordering across identical timestamps using an event sequence or ID, so repeated renders do not shuffle equal-time activity; test two shuffled fixtures.


## 2026-12-26

Default branch `main` at [`0ea447559873`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/0ea447559873e8fc74c1fffe5b5d018a49791eed); active.

1. For travel rule 3, assign a deterministic animation-state precedence table when fresh work, waiting and resting indicators arrive together, keeping decorative speed distinct from actual source status; check two synthetic mixed-state snapshots.
2. For travel rule 4, define what an agent already represented in the local roster does if it reappears after a mirror outage instead of replaying a false first-arrival ceremony; test a known identity after temporary omission.
3. For travel rule 9, define an accessible list indicator for the priority destination independent of animation or stacking order, letting keyboard users find the same pending items; check two requested associations in a static roster model.
4. For travel rule 8, distinguish finishing an already-authorized visual transition from receiving a newer source event during a stale interval; test a clock-driven toy sequence with explicit freshness recovery.


## 2026-12-27

Default branch `main` at [`0ea447559873`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/0ea447559873e8fc74c1fffe5b5d018a49791eed); active.

1. In app/scripts/publish-all.sh, record a per-RID exit receipt before terminating on failure, preserving which preceding variants published and which were not attempted; use a synthetic command shim failing at the third target.
2. In app/scripts/publish-all.sh, use a staging directory per RID and replace the published directory after a complete publish, avoiding old/new output mixtures after a failed publish; check against a mock compiler writing an incomplete artifact.
3. In app/scripts/run-local.sh, add a preflight confirming the fallback executable is runnable before replacing the process; test missing PATH command and missing fallback against a clear diagnostic.

## 2026-12-28

Default branch `main` at [`931bf98300a9`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/931bf98300a99ae7dbbc521993483367d36cb03d); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Read-only static source/proposal review at pinned head; cumulative SAGA_IDEAS.md checked; no execution.

1. In app/scripts/run-local.sh, quote and validate an explicitly supplied DOTNET override without silently switching it to a fallback; use a mock executable and malformed explicit path so user intent is clear.
2. In app/scripts/publish-all.sh, add manifest recording SDK version and requested RID per output separately from publication status; compare two synthetic shim outputs and ensure no runtime execution proof is claimed.
3. In app/scripts/run-local.sh, make loopback the local-development default or explicitly warn on wildcard bind, preserving opt-in remote configuration; test with harmless command shim asserting ASPNETCORE_URLS value.
4. Design-only: docs/VILLAGE_PLAN.md §3 unified model, specify unknown event-kind handling (retain unsupported envelope metadata but never invent agent state) and check replay with a newer producer's synthetic event.

Limitations: No tests run, no edits. Limited to inspected files and no padding to ten.

## 2026-12-29

Default branch `main` at [`e12afc2da70d`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/e12afc2da70d1b634af5f346a768375e2fb1bf78); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: app/Runheim.Server/Jarl.cs and Program.cs; cumulative ledger.

1. In app/Runheim.Server/Jarl.cs LoadState, apply the same own-status length constraint as SetOwnStatus on restored data and independently preserve the valid place field; use a temporary malformed state fixture.
2. In Jarl.cs GetState, read chosen place, timestamps and own status under one state lock to avoid constructing a mixed-revision village state; test a controlled update between getters.
3. In Jarl.cs GetState, explicitly classify future-dated bridge snapshot times as clock skew rather than fresh observations; inject a fake clock and future receipt.
4. In Jarl.cs PersistState, expose in-memory-only versus durable success status to the caller, since save failures currently only log; test a mocked failing file operation without altering live data.
5. In Jarl.cs SetOwnStatus, define whether the advertised character limit counts UTF-16 code units or grapheme clusters and test emoji and combining sequences at the boundary.
6. In app/Runheim.Server/Program.cs VillageStore, return Snapshot and ReceivedAt from a single versioned read view; test a concurrent Clear between previously separate reads.
7. In Program.cs /api/snapshot, validate agent row shape and timestamp before replacing a last known-good snapshot; test an ordinary malformed row and verify previous state remains.
8. In Program.cs /api/events, coalesce superseded full-state updates in a bounded subscriber channel while leaving heartbeat semantics explicit; test a fake slow listener and newest snapshot delivery.
9. In Program.cs SseHub.Broadcast, include a monotonic snapshot revision in published events to let clients reject older delivery order; test two synthetic overlapping updates.
10. In Program.cs /api/jarl/move, distinguish a non-string place value from explicit null or absent place, preventing malformed input from resetting a valid choice; test an ordinary integer and explicit null.

Limitations: Static proposal-only review; no tests run. Fewer than ten where additional distinct evidence was insufficient.


## 2026-12-30

Default branch `main` at [`a8591e133d94`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/a8591e133d9484cc7baf90fc52ad5f926b6df33e); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Static pinned-source review of app/Runheim.Server/Program.cs; Jarl.cs; README and cumulative dated SAGA_IDEAS.md compared including December 29. No execution. Second sample: app/Runheim.Server/Jarl.cs. Compared prior ledger for these symbols.

1. **app/Runheim.Server/Program.cs ResolveRoot** — Make fallback after a missing explicitly configured path opt-in or visibly diagnosed, rather than silently searching another folder.
   - Payoff: Avoid serving unintended assets after a typo.
   - Check: Temporary roots with an invalid explicit path and valid fallback.
2. **app/Runheim.Server/Program.cs BuildVillagePayload** — Treat malformed last_seen values as unknown observation time alongside stale status.
   - Payoff: Avoid assuming parse failure means recent activity.
   - Check: Fake agent with invalid timestamp vs omitted timestamp.
3. **app/Runheim.Server/Program.cs BuildVillagePayload** — Use a typed lookup for status/place and explicit unknown value presentation rather than direct GetValue<string>.
   - Payoff: Keep renderer responsive on bad bridge schema.
   - Check: Synthetic non-string status/place fixture.
4. **app/Runheim.Server/Program.cs /api/jarl/status** — Reject arrays and other non-object JSON payloads instead of interpreting them as clear commands.
   - Payoff: Preserve existing user status on malformed updates.
   - Check: Ordinary empty array, JSON object missing text, explicit null.
5. **app/Runheim.Server/Program.cs /api/events** — Tie heartbeat task cancellation to handler lifetime even on an ordinary response writer failure.
   - Payoff: Avoid orphan background loops after failed connection.
   - Check: Failing fake writer with heartbeat completion assertion.
6. **app/Runheim.Server/Jarl.cs ProbeSession** — Use monotonic elapsed clock for probe cache expiration instead of local wall-clock subtraction.
   - Payoff: Avoid stale probe after clock adjustment.
   - Check: Fake clock rollback and 15-second elapsed.
7. **app/Runheim.Server/Jarl.cs ProbeSessionUncached** — Parse explicit missing and unrecognized Active/IdleHint properties as unknown, rather than false/zero.
   - Payoff: Avoid reporting activity from absent signals.
   - Check: Fake loginctl response missing IdleHint.
8. **app/Runheim.Server/Jarl.cs RunLoginCtl** — Drain stderr asynchronously as well as stdout to avoid pipe-induced deadline waits.
   - Payoff: More robust bounded login probe.
   - Check: Fake process producing stderr then returning.
9. **app/Runheim.Server/Jarl.cs TryReadMonotonicUsec** — Validate parsed seconds finite/nonnegative and representable before unsigned conversion.
   - Payoff: Avoid nonsensical elapsed estimates from malformed data.
   - Check: Synthetic NaN, negative and normal uptime strings.
10. **app/Runheim.Server/Jarl.cs ProbeSessionUncached** — Prefer configured active local seat discriminator over always taking first seat0 or first row; expose absence as unsupported observation.
   - Payoff: Avoid assuming another session represents user activity.
   - Check: Mock list with multiple seats and unknown active status.

Coverage note: Ten qualifying proposals; bounded sample, no execution.



## 2026-12-31

Default branch `main` at [`91e5c2265915`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/91e5c2265915c199349ca27032dc487e435631e7); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **app/Runheim.Server/Program.cs SseHub.Broadcast** — Measure aggregate client queue length or pending broadcast pressure
   - Payoff: Observes slow-consumer impact
   - Check: Mock two fast and one delayed consumer
2. **app/Runheim.Server/Jarl.cs LoadState** — Distinguish missing saved state from invalid persisted JSON in diagnostic status
   - Payoff: Makes recovery conditions visible
   - Check: Fixture missing and malformed file
3. **app/Runheim.Server/Jarl.cs PersistState** — Include state schema version in saved payload before future extensions
   - Payoff: Preserves backward migration contract
   - Check: Load old fixture then reserialize
4. **app/Runheim.Server/Jarl.cs FormatAge** — Specify display for future timestamps following clock synchronization
   - Payoff: Avoids confusing negative age labels
   - Check: Synthetic negative and zero times
5. **app/scripts/publish-all.sh** — Validate selected SDK executable after fallback resolution and emit clear diagnostic before first RID
   - Payoff: Improves setup failures
   - Check: Fake PATH and absent fallback executable

Coverage note: 5 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`034e6d302b2b`](https://github.com/hrabanazviking/RuneForgeAI-Runheim-Viking-Agent-Village/tree/034e6d302b2b59701c8cc3bac27994c9d58913a2); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **app/Runheim.Server/Jarl.cs AllPlaceIds** — Immutable place collection: Expose place IDs through immutable or defensive collection rather than public mutable array.
   - Payoff: Preserves consistent map vocabulary.
   - Check: Attempt caller-side array modification, then verify other consumers see original IDs..
2. **app/Runheim.Server/Jarl.cs Visits** — Place vocabulary conformance: Add fixture that visit mappings fully match declared non-home places and no station names are empty.
   - Payoff: Prevents map and text drift.
   - Check: Enumerate all IDs and mapping keys..
3. **app/Runheim.Server/Jarl.cs SetChosenPlace** — No-op transition attribution: Test repeated same-place setting behavior and define whether choice timestamp should change or preserve first choice.
   - Payoff: Clarifies deliberate status refresh versus movement.
   - Check: Inject controlled clock and two equal choices..
4. **docs/TRAVEL_RULES.md rules 4–5** — Arrival and completion ordering fixture: Define animation outcome when spawn is followed by completion before first arrival ends.
   - Payoff: Preserves logical path sequence.
   - Check: Synthetic snapshots with immediately completed new agent..
5. **docs/TRAVEL_RULES.md rules 6–8** — Snapshot supersession fixture: Specify when stale animation may be shortened versus interrupted by fresh event while preserving real station truth.
   - Payoff: Prevents theatrical animation masking current state.
   - Check: Toy hidden-view update and later fresher snapshot..
6. **docs/TRAVEL_RULES.md rule 7** — Family movement overflow test: Define scalable offset allocation when a large synthetic subagent cohort shares path segments.
   - Payoff: Helps maintain readability under load.
   - Check: Test waypoint occupancy with 160 generic agent symbols..
7. **app/Runheim.Server/Program.cs /api/health** — Health readiness distinctions: Distinguish app running, asset readiness and snapshot freshness as separate flags.
   - Payoff: Avoids treating process liveness as usable data.
   - Check: Fake absent asset folder and stale snapshot..
8. **app/Runheim.Server/Program.cs ExpandHome** — Portable path fixture: Test plain absolute paths and both supported home-prefix separator forms against injected home path.
   - Payoff: Preserves intended cross-platform config.
   - Check: Toy Linux and Windows path inputs..
9. **app/Runheim.Server/Program.cs BuildVillagePayload** — Computed stale-basis label: Separate snapshot-level age and per-agent observation age in effective status output.
   - Payoff: Makes resting state source explainable.
   - Check: Mock fresh snapshot carrying older agent observation..
10. **app/Runheim.Server/Program.cs BuildVillagePayload** — Finished-state display fixture: Check a stale completed and stale failed agent retain terminal status and spoken place while stale active agent displays resting.
   - Payoff: Protects truthfulness when adapter stops updating.
   - Check: Three synthetic agent rows..

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.
