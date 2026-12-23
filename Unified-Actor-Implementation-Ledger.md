# Unified actor implementation ledger

This ledger reconciles the [Unified Actor Architecture design](Unified-Actor-Architecture) of 20 December 2026 with source evidence. **Direction is not implementation.** Read-only BOR actor diagnostics are in progress; they are not a completed generic lifecycle, actor registry, debugger or configurable ownership system. Status reflects static source inspection unless a test is explicitly identified. No build or runtime acceptance is implied.

## Ownership correction

The new architecture supersedes earlier claims that inventory must belong to a player or progression must belong to a character. Current services implement player-owned inventory and character-specific progression in supported paths; those are existing implementation behavior and possible editable reference configurations. The agreed direction makes ownership and persistence configurable, with optional inventory, progression, currency and other systems. Migration and compatibility require separate design and verification.

## Evidence and reconciliation

| Area | Source evidence and status | Remaining work / verification |
| --- | --- | --- |
| Actor and script boundary | **Partial:** `src/scripting/actor.c` binds SurgeScript `Actor` as a rendering/animation component. `assets/game/scripts/bor.ss` composes that with `BORController`; `src/bor/bor_bridge.c` exposes bounded native controller operations. | Define general definition, instance, character, player, placement and resource identities without renaming or duplicating the existing visual component. Preserve one motion authority. |
| Health and lifecycle | **Conflict with general direction:** `src/bor/bor_core.c` requires a valid idle animation in `bor_init`, refuses ordinary actions for zero-health/dead actors, and the BOR bridge hides its dead sprite after a delay. | Every general actor needs health/integrity and explicit damage/death permissions. Specify alive, hurt, die, dead, kill, revive, spawn, despawn, respawn, restore and destroy; death does not itself mean disappearance. Support nonanimated actors and missing death animations. Existing BOR behavior remains an adapter to reconcile, not a universal model. |
| Damage and rewards | **Partial:** `bor_damage_with_bonus` reports defeat on a positive-to-zero health transition and rejects repeat hits on dead targets. | Preserve once-only outcomes and avoid duplicate rewards. General damage, hurt, interruption, force, immunity and death permission must remain distinct and configurable. |
| Player, character and data ownership | **Current service behavior:** supported inventory and learning paths use player/character-specific ownership. **Planned:** configurable value ownership and persistence. | Map owners and consumers, identify migration and save implications, and preserve existing progress. Do not copy fixture ownership into the core actor definition. |
| Movement and physics | **Partial:** the native platform controller and `.physics` profiles provide existing movement; BOR can request motion. Box2D props are experimental. | Keep one authoritative movement owner; design explicit handoffs and collision capabilities. A visual animation fallback never grants movement. |
| Script operations and debug | **Partial:** native `BORController` bindings provide specific calls. The event editor currently labels arbitrary script execution unbound, and `src/scripting/console.c` leaves `Console.readline` unimplemented. A command console is not established. Mech and Atlas implemented read-only copied live-BOR snapshots and their diagnostics display in source; syntax checks passed, while linked-build and interactive verification remain pending. | Reconcile script operation exposure, typed parameters/returns, descriptions, units, side effects and safe lifetime handling. Diagnostic snapshots must not be presented as generic actor lifecycle or editable commands. |
| Authoring and spawners | **Partial:** the editor and shared drafts support selected services; the bundled non-roster actor template registry has no definitions. | Design reusable modules/classes and owner-aware overrides before an indexed registry; define spawner eligibility and visible unresolved overrides. Respect the separate prefab pause. |
| Tests and evidence | **Scoped:** `src/bor/bor_core_test.c` targets the kernel; `src/bor/bor_bridge.c` includes historical in-engine scenario ticks for several services. | Determine which scenarios run in current packaging and add meaningful focused and connected checks. Historical fixtures and source controls alone do not prove current integration. |

## Compile-readiness checkpoint

Targeted syntax-only compiler checks passed for the changed BOR core, bridge, host, gameplay, progress, health-effect, editor and authoring translation units, plus the BOR core test source. Nine changed terrain, environment and authoring translation units also passed syntax-only checks. The three newly added environment sources used flags from an existing environment translation unit because the local compile database predates them. Existing compiler warnings remain; one newly introduced operation-inventory indentation warning was corrected.

These checks did not link or run the application or its tests, and they do not prove a clean full build, runtime safety or historical save compatibility. The actor teardown and checkpoint limitations below remain open. New source files must be included in any source commit or package.

After that checkpoint, an incremental native compile and link passed after fixing a terrain diagnostic call to match its current probe signature and recovering a missing cached SurgeScript archive. Configuration was also checked with a deliberately missing cached archive: CMake rediscovered the available library, and the source-content check passed. The existing installed build was not replaced. A clean-from-scratch build, staged package and gameplay acceptance have not been verified by this check.

## Verified adapter trace and tool research

Mech traced the current BOR adapter and service seams in source. These are bounded implementation observations, not a generic actor contract:

- `src/bor/bor_bridge.c` allocates a runtime lifetime for a live adapter slot. This identifies that live instance; it is not, by itself, a stable persistent world identity.
- A fatal hit's result is passed to `bsl_host_combat_result` with source and target lifetimes, action and hit episode. In the existing `src/foundation/foundation_host.cpp` path, progression accepts the result only for bound participants with a roster-bound source; supported defeat rewards and loot then use the victim's model and lifetime. This is current service behavior, not a universal ownership or reward policy.
- The current controller destructor unbinds its lifetime and tears down its actor resources. Host unbinding clears or retires associated conversation, interaction, placement, particle/acoustic, roster, action and progression bindings according to the existing service path. This cleanup is tied to actual unbinding, not proof that death must destroy a general actor.
- Checkpoint reconstruction has a preparation/preflight and publish/commit sequence in the existing adapter and host. It must not be generalized into a claim that arbitrary persistent actors or retained dead states are already implemented.

A general persistent death lifecycle needs an explicit adapter and agreed identity, reward, removal, restoration and ownership policies. Preserve the existing once-only and cleanup guarantees while those policies are reconciled.

Atlas located OpenBORStats v0.67 packaged binaries, documentation and templates, but no Delphi source in those copies. The public [OpenBORStats repository](https://github.com/OpenBOR/OpenBORStats) contains Pascal/Delphi source; its correspondence to the examined v0.67 package and the exact applicable license remain unverified. The package license text contains an additional binary-release clause. Source correspondence and the scope and validity of relevant terms need review before integration or redistribution; these observations do not determine legal effect or permission. A representative enemy model includes frames, delays, offsets, boxes, attacks, movement and unknown/opaque directives; an importer must preserve or explicitly report unsupported directives rather than silently discard them.

Signed: Scribe, based on Mech and Atlas source/reference review.

## Confirmed health and kill rules

For an actor that can receive damage but cannot die, use a very large health pool and restore it after each damage resolution so it does not reach zero. A system kill request takes priority; scripted kill requests are subject to resistances and immunities. These are confirmed direction, not yet proof that current BOR or generic actors implement the rules. Incoming immunity/resistance and trusted request provenance require actual consumers and validation; the existing BOR damage mask is not an incoming immunity contract.

## Script metadata and frame-source evidence

The inspected SurgeScript APIs expose function names and arity, not declared parameter/return types, descriptions, units or side-effect contracts. Rich command-browser metadata requires an explicit registration mechanism and must not infer types from names or arity. In the current BOR adapter, the velocity getters call a helper that updates cached adapter velocity, so they are not strictly side-effect-free.

In one representative OpenBOR model, source inspection against pinned revision `b1676f9` found that animation setup clears prior collision lists and offsets, frame delay/offset/body/attack values persist until changed, an all-zero attack box is omitted by the clone check, and a sound request is cleared after its frame. See the [animation reset](https://github.com/DCurrent/openbor/blob/b1676f9/engine/openbor.c#L14635-L14677), [frame construction](https://github.com/DCurrent/openbor/blob/b1676f9/engine/openbor.c#L16937-L17000) and [zero-coordinate check](https://github.com/DCurrent/openbor/blob/b1676f9/engine/openbor.c#L7067-L7094). This is parser/source analysis, not a runtime test of the loose sample. Existing `BorFrame` stores one body and attack rectangle while the reference supports indexed collision lists and separate depth directions; unreviewed conversion could lose data. Other directives and timing semantics remain to be verified.

## Legacy health arithmetic seam

Combat and landing damage in the existing BOR adapter now call a shared, explicitly legacy health-arithmetic function. It preserves their different existing saturation behavior, existing training-dummy handling and combat reward/reaction ordering. The existing BOR core regression suite passed 167 checks, including focused arithmetic cases; the bridge passed syntax checking. A packaged build and gameplay checkpoint have not been run. This seam is not the confirmed non-dying policy, a generic damage authority, incoming immunity or a system/script kill API. Item effects, checkpoint bounds and reconstruction still need reconciliation before that policy can be supported consistently.

## Shared declarations and live health capacity

The foundation-side duplicate BOR header now forwards to the canonical BOR declaration rather than maintaining a second structure definition. An adapter accessor supplies live actor health capacity to supported item effects, UI/status, checkpoint checks/recovery and roster attachment during binding, checkpoint preparation and reset; for now it returns the existing model health, so it does not implement a per-instance capacity or alter authored defaults, roster limits or save formats. The BOR core suite passed 169 checks; affected translation units passed syntax checks, and an isolated C/C++ link and heal/clamp/dead parity check passed. A packaged build and connected gameplay/checkpoint test remain pending.

The existing item-heal arithmetic now also calls a dedicated legacy BOR helper in source. The item adapter retains its prior eligibility checks, and the helper uses the same wide intermediate and current health maximum; it does not implement a general healing or revival policy. A static peer review checked arithmetic and C/C++ linkage. Five focused arithmetic cases have since been added to the BOR core test source. An opt-in **View > Live diagnostics > Legacy health checks** action exercises synthetic effect eligibility and application, including refusal to heal dead actors, and legacy combat and landing damage arithmetic. It does not touch the live session and does not implement the planned non-dying policy. Neither the changes nor these checks have been built or run.

The confirmed non-dying policy still needs a single consistent damage resolution path, incoming immunity and trusted request provenance, a per-instance capacity policy, and checkpoint/roster reconstruction that can validate and restore it. Existing roster persistence restricts HP to one million; changing the ceiling or save format requires explicit compatible design, not an unchecked increase. The live accessor is a preparatory boundary, not evidence that these policies work.

## Live health diagnostics

The read-only BOR adapter snapshot now exposes current HP, model starting HP, current adapter health capacity, and whether the model uses the legacy training-dummy exception. Missing-model values are shown as unavailable. Capacity currently resolves to model health; keeping it distinct makes later per-instance capacity observable. Training-dummy behavior is not a general non-dying policy. This is source-only and has not been built or interactively verified.

## Health-policy reconstruction trace

Current actor initialization binds a newly allocated runtime lifetime after model initialization. Roster attach/detach carries HP, not a general per-instance health policy. Checkpoint capture currently records roster HP and selected service/loot state; non-roster actor HP is reconstructed from model defaults and selected receipts. Its prepare/commit path validates actor HP and stages bodies before publishing. The same actor reconstruction routine is also used by teleportation and calls `bor_init`, so actor-side state added without an explicit restoration plan could be cleared by a same-level teleport as well as a rewind. Cross-level travel recreates actors and does not currently carry arbitrary actor policy.

Durable progress currently stores character HP, with an existing one-million HP roster-validation limit, but does not store general per-instance policy or stable world-actor differences. A future policy must define its owner and lifetime, jointly validate capacity and HP, preserve the old-format/default path, include the appropriate checkpoint snapshot and restore it atomically, and use stable logical identities for durable world state. Do not equate the current runtime lifetime or slot with persistent identity. Session-only behavior must not be presented as durable or silently discarded at travel.

Trusted system kills and resistance-aware scripted requests require separate authorization paths and one accepted defeat/reward event; a caller-supplied script boolean must not grant system authority. The current outgoing damage mask is not an incoming immunity contract. These are prerequisites for implementing the confirmed rules, not completed features.

The eventual non-dying damage path must keep health above zero even when a single hit exceeds the pool or arithmetic approaches numeric limits, while still allowing the accepted damage and reaction to resolve before the pool is restored. A protected hit must not briefly enter a death state or issue defeat rewards. A trusted system kill has priority; a scripted kill must be evaluated against the actor's applicable resistances and immunities. All other health mutations, reconstruction and rollback need a consistent policy boundary before this can be enabled. These are verification obligations, not a new save schema or implemented behavior.

## Health resolution and restoration ordering

The existing BOR combat bridge forwards the resolved hit result to gameplay rewards and impact handling before it runs the target reaction. A future health authority must therefore return health and defeat information that already agree: correcting a defeat flag afterward could award a protected target's defeat. The future non-dying path must preserve accepted hit reactions without publishing zero health or emitting a defeat. Scripted and trusted system kill requests need distinct authority; the existing outgoing damage mask is not incoming immunity.

Reconstruction, healing and damage are different operations. Same-level teleport and checkpoint restoration currently reinitialize actor state; cross-level travel can create a different instance. Definition-derived policy can be resolved again, while any instance override needs an explicit owner, lifetime and persistence choice. Policy and health must be validated and restored together without bypassing checkpoint preflight. Existing v1–v3 progress behavior, the roster limit and atomic save replacement remain unchanged until migration is designed.

Before implementation, reconcile the classification of out-of-bounds death, scripted kill interaction with an actor forbidden to die, and impact accounting for hits larger than the protected pool. Focused checks must cover provenance and immunity, oversized damage, reactions and once-only rewards, legacy behavior, teleport and checkpoint restoration, cross-level reconstruction, and compatible or corrupt saves. These are design and verification requirements, not implemented services.

## Actor removal and script-operation visibility

A source review identified a potential stale-pointer hazard during actor destruction: host unbinding performs fallible cleanup before removing its actor binding, while the controller proceeds to free the actor. Source now includes a narrow safeguard, called after unbind returns, that removes exact actor-pointer matches from the active and retained sessions’ effect bindings and the matching global binding before further teardown. It does not change roster health. A static review conditionally passed this limited change, and four in-memory effect-binding checks were added; neither has been built or run.

This does not complete safe retirement. Source now has a per-controller guard against direct recursive destruction, and the outer fault boundary isolates its cancellation, notice and UI-release attempts and prevents recursive fault recovery. Static review conditionally passed both changes; they have not been built or run. The pointer safeguard still cannot run if a `noexcept` destructor terminates during unbind, and other teardown callbacks, object-manager lifetime, stale roster lifetimes, partial service cleanup and rollback remain unresolved. Fault-injection and connected teardown checks are required before treating the risk as resolved.

**View > Live diagnostics > BORController bindings (partial)** now provides a small curated list of existing binding names, argument counts and guidance. It is manually maintained, may drift from registration, and is neither a complete method registry nor a command executor. Velocity getter descriptions note their cached-motion refresh. More complete typed metadata and an operation browser still require an authoritative registration contract. This source-only addition has not been built or run.

The tracked event failure notice now distinguishes existing error categories and, where available, gives the failed command row. It continues to warn that earlier effects remain applied. It reports the tracked event only and does not infer a specific cause for an ambiguous denial. This source-only change has not been built or run.

## Checkpoint provenance and fault observability

Checkpoint restoration can swap in the staged roster before actor health has been rewound. If actor unbind fails in that interval, pointer and lifetime identity do not establish which health value is authoritative. A fallback that blindly detaches with live HP could overwrite the staged checkpoint value. Roster retirement must therefore use explicit transaction provenance; the retained rollback roster must not be modified by guessing from its current role. No fallback was added.

**View > Live diagnostics > Host fault counters** now exposes copied, process-lifetime counts of exceptions caught in host-boundary bodies, their subset occurring during recovery, and exceptions caught by individual recovery steps. The counters do not detect termination inside `noexcept` operations, account for every possible failure, or prove that recovery succeeded. They assume engine-thread access; that assumption has not been audited across every host-boundary caller. This source-only diagnostic has not been built or run.

A fully isolated fault-injection check requires a production-used boundary that accepts local state and nonallocating injected callbacks. Extracting the shared boundary without changing nesting and exception behavior needs a reviewable design and verification; a separate imitation would not verify the production path. Actual checkpoint, VM and rollback behavior still require connected tests.

## Definition and spawn binding prerequisites

Character definitions and non-roster actor templates currently have distinct identities and neither contains a health-policy definition. The template catalogue is currently empty. A BOR model can be referenced by more than one definition, so its model name alone cannot identify character- or template-specific policy. The existing factory initializes the model before binding the character or template identity, while same-level reconstruction reinitializes the actor. A per-instance field alone would therefore be lost or could resolve to the wrong owner.

The next implementation needs a typed resolver that accepts the actual stable character or template identity and distinguishes a valid legacy default from an unknown or invalid definition. Its result must be staged at binding and reconstruction before publishing the actor; cross-level creation must resolve the same definition again. Any individual override needs its own declared owner and lifetime rather than being inferred from a temporary actor slot. This does not prescribe a storage format or imply that a resolver or policy is implemented.

The existing event-driven actor spawn is not a general world spawner. Event validation requires character context, and the host additionally requires an enabled matching player session. Authoring references the actor-template catalogue, which currently has no entries. Releasing just one of these restrictions would leave the other validation and authorization paths inconsistent. The event editor now explains the empty actor-template list and current player-session requirement in source; this has not been built or interactively verified. World-origin events and their ownership remain separate design work.

## Baseline verification gaps

The existing BOR gameplay, checkpoint and teleport scenarios are compiled into the engine and exercise bounded ownership, temporary/permanent rewind, same-level travel and some failure paths. Their historical fixture levels and launch configuration are not present in the clean starter package, so they are not currently a verified one-command isolated checkpoint. Do not run them against normal progress or restore old laboratory content to the product merely to make them launch.

An opt-in **View > Live diagnostics > Legacy roster checks** action is now present in source. It exercises a synthetic, in-memory legacy roster without using the current session or reading or writing progress. The 16 checks cover boundary HP, rejected restores preserving previous values, selected and inactive zero-HP characters, and attachment conflicts and rebinding. A temporary direct native invocation passed before this action was integrated; the complete application and its interface have not yet been built or interactively verified. This is a legacy baseline, not a save-codec or checkpoint reconstruction test, and the one-million limit is not a proposed general actor rule.

A separate opt-in **View > Live diagnostics > Progress codec checks** action is now connected in source. It uses synthetic in-memory data without reading or writing save files or changing the session. Its intended checks cover the current unbounded, bounded-inventory and revoked-ability formats, reconstruction of selected HP and revocation, malformed or unsupported data, and refusal of out-of-range legacy HP and inventory capacity. The integrated action has not been built or run. A same-implementation round trip cannot establish historical compatibility.

Fixed version-1/version-2 progress-codec golden inputs and a disposable connected checkpoint scenario remain missing. These gaps are not proof the code fails. Before changing capacity or persistence, establish old/new save compatibility, missing/corrupt input handling, same-level teleport, temporary/permanent checkpoints and failure without modifying normal progress or authored levels.

## Candidate first opt-in lifecycle slice

The following is a **candidate for reconciliation**, not implemented behavior or an approved general actor design. Mech's source trace identifies an opportunity to study an opt-in BOR-controller path while keeping `BorActor.health` the sole health owner for participating BOR instances. The existing fighter path and its default behavior must remain unchanged. Other actor kinds, including nonanimated actors, still need their own compatible integration design; this candidate does not define a universal schema or a second health authority.

For an opted-in BOR actor, explore a single zero-health transition through **dying** to retained **dead**, with each transition occurring once and completion when no death animation exists. Health restoration and explicit revival remain separate. This does not imply death removes the instance. Existing fatal-hit and reward receipts must be preserved; scripted kill/reward behavior and durable logical identity are **unbound until designed**, not automatic consequences of this proposal. Despawn, destruction, checkpoint reconstruction and persisted state require explicit policies and adapters.

Before implementation, resolve at least:

- Damage-disabled actor health and the precise zero-health boundary outside the confirmed damageable/non-dying case.
- Trusted system-versus-script request provenance, resistance evaluation, and how privileged system requests are exposed without giving ordinary scripts an implicit bypass.
- Ordering and ownership of damage, fatal result, dying/dead transitions, presentation, emitted events and any reward.
- Completion and interruption of missing, looping or invalid death animations, without granting abilities through visual fallback.
- Healing while dying or dead, explicit revival requirements, repeated fatal requests and event reentrancy.
- Restoration of retained dead state, identity and lifecycle across checkpoints and saves, including failure and migration behavior.

Focused checks should cover each decision, repeated fatal hits and once-only outcomes, missing/looping animations, no implicit resurrection, and unchanged default BOR fighter behavior. A later connected test must also establish that actor removal, scene teardown, rewards and persistence do not duplicate or leave stale references.

Signed: Scribe, based on Mech's lifecycle trace and proposed candidate.

## Staged priorities

1. Finish the source/ownership audit, including current lifetime handles, save/checkpoint ownership and bridge cleanup. Publish precise working, partial, missing, conflicting and unverified findings.
2. Establish observable, read-only actor diagnostics using existing runtime authority. Verify snapshots and actor removal; do not make debug state another owner.
3. Reconcile a generic actor health/lifecycle contract with the existing BOR adapter and SurgeScript operations. Decide permissions, death transitions, nonanimated fallbacks, identity and reconstruction before choosing implementation or storage; no standalone component is presumed to be the accepted solution.
4. Design and validate reusable modules, declarations, override ownership and shared drafts. Then integrate state/animation, actions/effects and movement/collision through existing authorities.
5. Add spawners and selected-value persistence with explicit IDs and owner/scope; connect existing gameplay services before general authoring or indexing.
6. Demonstrate the connected single-player scenario, then expand coverage. Multiplayer, taming/mounts, prefab implementation and advanced specialized mechanics remain deferred.

## Initial acceptance checks

- A nonanimated lightbulb with health can become dead, stop emission and remain present; explicit despawn/destroy are separate. Missing death animation cannot strand the transition.
- Repeated fatal hits yield one death/reward chain. Damage permission, indestructibility, healing and explicit revival remain separate. Verify behavior and compatibility for existing BOR actors rather than changing them implicitly.
- A boulder can receive external physical displacement without gaining intentional locomotion or a second movement owner.
- Script and debug requests use the same owned operations as gameplay; stale handles and scene teardown are safe. Read-only diagnostics do not modify gameplay.
- Ownership-aware spawner overrides apply only to declared eligible properties; same-name unrelated properties stay separate, invalid overrides remain visible, and persisted values are restored according to their owner/scope.
- In a connected single-player run, select/spawn/control, move/attack, defeat and receive one reward, collect/use an item, travel, checkpoint/respawn, save/reopen and switch actors without duplicate rewards or stale references.

See [Actor standards research brief](Actor-Standards-Research-Brief), [Engine status](Engine-Status-2026-12), [RPG systems](RPG-Systems), and [Combat and actors](Combat-and-Actors). Exact contracts, schemas, API spellings and transition policies still require reconciliation. Signed: Scribe.
