# Eliash-curator implementation plan

**Eliash-curator gathers information and guides Golem14’s cognitive work in Chelm.**

Status: **planned; implementation and acceptance are pending**. Reviewed 30 November 2026.
Tracker: [#1](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/1).
Starting points: [concept](CONCEPT.md) and [learning agenda](LEARNING_AGENDA.md).

## What this plan delivers

Develop a useful curator gradually from demonstrated application needs. Eliash will share methods for gathering/preparing information and coordinating authorized cognitive activities, so each new application need not rebuild them.

The first result should be a small, working, well-understood set of routines used by Research Notebook. A broader method/connector catalogue grows from later evidence. This is a plan for implementation, not a claim that the backend or connectors already exist.

Do not choose a programming language, framework, database, bus, API shape or mandatory service before the observed workflows explain the need. Technical decisions belong to the later extraction step and should remain proportional to that first useful scope.

## Responsibilities to preserve

| Component | Responsibility |
| --- | --- |
| Application / Research Notebook | Purpose, domain guidance, permissions, study/user experience and app storage |
| Eliash-curator | Collection and evidence preparation; coordination of authorized investigation/follow-up |
| Chelm-host | Accepted intake, work ownership, canonical runtime and controlled validation/publication/receipts |
| Golem14-harness | Evidence/memory/cognitive meanings, retrieval and validation rules |
| Shem or another compatible cognizer | Actual interpretation and inference |

Eliash guides work within the app's authority. It does not replace the host task engine, become another canonical knowledge store or treat a newly discovered question as permission to collect more. It remains optional: apps may still submit/read/request work through Chelm directly, and a compatible existing agent may supply cognition without Shem.

## Delivery phases

### A. Agree the activity and learn from real notebook work

Start with understandable briefs and user journeys: investigate a subject, collect a supplied URL/text, compare accounts, verify a claim, deepen a finding, correct evidence and stop/continue.

Observe concrete Research Notebook implementations as they become available. Record success and failure, the method/interface actually available, provenance and progress issues, and what is notebook-specific versus reusable.

This does not require finishing the whole notebook or publishing its hosted version first. Notebook developers should solve immediate useful needs without waiting for an Eliash framework. An unimplemented plan or synthetic fixture alone is not an observed live workflow.

### B. Develop the reusable behavior

Use that evidence to derive collection/preparation and cognitive-direction routines. Keep original evidence and source revisions inspectable, report unavailable/partial access, preserve disagreement, and distinguish repeated material from independent corroboration.

Keep explain/compare/verify/challenge/deepen behavior bounded. New evidence enters through Chelm and normal analysis before it is presented as analyzed memory. The cognizer interprets; Eliash coordinates the permitted work.

Make progress and continuation understandable. Collected material, accepted intake, completed cognition and durable saving are different events. Unknown outcomes require reconciliation, not an assumption of failure or another execution.

### C. Extract the smallest backend and use it back in the notebook

Once the selected routines have observed behavior, decide what minimal shared interface/backend they need. The decision may favor embedded routines, an agent workflow, local invocation or another demonstrated access route. No service or remote protocol is required simply because it could be built.

Adapt the existing working behavior instead of independently designing a replacement. Introduce only the contracts and state the chosen scope requires, consuming the public host/Harness interfaces.

Use the shared implementation back in Research Notebook. Retain its app-owned study model, screens, guidance, permissions and storage bindings. Compare before/after behavior, including failures, and confirm the extraction removes real duplication rather than adding unnecessary coupling.

### D. Qualify a useful subset and expand from evidence

Release the first advertised subset only when collection, authorized cognitive work, provenance, progress and recovery have observed acceptance. It can be small, but its claimed scope must work.

Challenge reuse with another meaningful notebook workflow or another source family. Git and TFS/Azure DevOps are possible follow-ons; neither is automatically a first-release requirement. Individually scope and qualify each connector rather than implying a generic interface gives access to every source.

The first qualified release need not wait for optional expansion. Completing the broader tracker includes the agreed second-use evidence; it does not require an unlimited connector catalogue or another entire application.

## Work packages and dependencies

| Phase | Work package | Depends on | Concrete outcome |
| --- | --- | --- | --- |
| A | [#2](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/2) — EC-01: scenarios, brief and boundaries | — | Reviewed user journeys, ownership and first useful scope |
| A | [#3](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/3) — EC-02: notebook experience and reuse map | [#2](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/2) | Real observed workflows, limits and extraction recommendation |
| B | [#4](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/4) — EC-03: collection and preparation | [#2](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/2), [#3](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/3) | Shared methods preserving original evidence and revision identity |
| B | [#5](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/5) — EC-04: investigation and follow-up | [#2](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/2), [#3](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/3) | Bounded authorized work using existing cognitive contracts |
| B | [#6](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/6) — EC-05: progress and resume | [#4](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/4), [#5](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/5) | Truthful states and tested revision/recovery behavior |
| C | [#7](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/7) — EC-06: minimal shared backend/interface | [#4](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/4), [#5](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/5), [#6](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/6) | A justified implemented extraction with matching examples/specifications |
| C | [#8](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/8) — EC-07: use Eliash back in the notebook | [#7](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/7) | Demonstrated reuse without moving app-owned responsibilities |
| D | [#9](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/9) — EC-08: second use and method catalogue | [#7](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/7) | Evidence that tests generality; individually scoped next extensions |
| D | [#10](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/10) — EC-09: qualify and release useful scope | [#8](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/8), [#6](https://github.com/apenczolgolonabijorbiper/eliash-curator/issues/6) | Observed integration/semantic/failure evidence and accurate release scope |

EC-03 and EC-04 may be developed independently after the scenario/experience work. The release package need not wait for EC-08 unless it advertises that additional scope. EC-08 may run alongside first-release qualification or afterwards. This is dependency ordering, not authorization to start other project work or deploy anything.

## Research Notebook as the learning source

Use the existing notebook work rather than create competing implementation plans:

| Notebook work | Eliash learning |
| --- | --- |
| [#5: research profile and source provenance](https://github.com/apenczolgolonabijorbiper/research-notebook/issues/5) | Which evidence/source/brief concepts generalize and which remain domain-specific |
| [#6: bounded collection and intake](https://github.com/apenczolgolonabijorbiper/research-notebook/issues/6) | Actual acquisition methods, limits, source preparation and accepted-delivery behavior |
| [#7: cognition and study cycles](https://github.com/apenczolgolonabijorbiper/research-notebook/issues/7) | Compare/verify/deepen/correct routines, permissions and cumulative bounds |
| [#8: notebook UX and evidence inspector](https://github.com/apenczolgolonabijorbiper/research-notebook/issues/8) | What users need to see about provenance and progress; presentation stays app-owned |
| [#9: continuation and runtime checkpoints](https://github.com/apenczolgolonabijorbiper/research-notebook/issues/9) | What private operational information needs continuity versus host-owned durable state |
| [#13: notebook acceptance](https://github.com/apenczolgolonabijorbiper/research-notebook/issues/13) | End-to-end usefulness, real tool access and failure behavior |

For each selected capability, retain: the user need; source notebook issue/change and version; what actually happened; known failures/unknowns; the reuse/app/host ownership decision; and a meaningful counterexample or second use. Use the [learning-note guide](LEARNING_AGENDA.md).

Do not collect private notebook data, secrets or personal history into a public repository. The notebook should not become an installed dependency of other Eliash applications.

Any later modification in the notebook should be a narrow reviewable integration there, coordinated with its own current work. This planning task changes Eliash documents/issues only.

## Reviewed ecosystem snapshot

This is a dated observation, **not an installation lock or qualification of Eliash**.

| Project | State checked on 30 November 2026 | Planning implication |
| --- | --- | --- |
| Eliash | Concept/learning documents only | All implementation and acceptance below remain pending |
| Research Notebook | Planning PR #14 merged on 28 November; master [123b5f111614](https://github.com/apenczolgolonabijorbiper/research-notebook/commit/123b5f1116149dd7c18cd0835efc6d77d7bea34e) contains README/LICENSE/planning docs, no runnable app | Real observations must follow actual implementation; its 24 November dependency wording is historical |
| Chelm-host | Published [1.5.0](https://github.com/apenczolgolonabijorbiper/chelm-host/releases/tag/v1.5.0), release target d72d71e0b73af885e11171bb52f9e9445885878b | Consume current public intake/task/provider/session/routing facilities rather than duplicate them |
| Harness | Published [0.16.0](https://github.com/apenczolgolonabijorbiper/golem14-harness/releases/tag/v0.16.0), release target 934b007de13e64f364bace7bb52f4f599e6b8b20 | Current host catalog qualifies this Node-based reference for file work, cognition and providers |
| Shem | README describes 0.1.0-dev.1 candidate on an older implemented pair; no latest stable release was returned | Optional implementation; recheck actual qualified route before selecting it |

The [released host compatibility catalog](https://github.com/apenczolgolonabijorbiper/chelm-host/blob/v1.5.0/harness-compatibility.json) sets the current Node-runtime minimum at Harness 0.16.0. Do not inherit the notebook proposal's older 1.3.0/0.13.0 or Python-runtime assumptions as new Eliash deployment requirements.

[Cognizer routing](https://github.com/apenczolgolonabijorbiper/chelm-host/blob/v1.5.0/docs/COGNIZER_ROUTING.md) has been published since Chelm 1.4.0; it is no longer merely a proposal. A curator coordinates authorized work and may respect an existing app/host selection, but does not select or qualify an implementation by assertion. A host routing release does not establish Shem model quality or latest-pair qualification.

Before each implementing/merging/releasing slice, review current public contracts, supported published versions and required capabilities. Retain exact identities of packages actually used in tests while accepting only explicitly qualified feature support. The planning baseline must evolve; do not claim all future or historical releases are compatible, bypass upstream checks or permanently freeze the product to today's versions.

## Technical decisions deferred until they are useful

Still open: language/framework, storage of minimal curator operational state, function/command/agent/remote interface, deployment and packaging, source-adapter shape and whether semantic assistance improves curation.

The extraction decision should explain the need, alternatives and evidence. It must preserve host/Harness ownership, fit the selected environments and keep source-specific access separate from domain-specific meaning.

When technical code/contracts first appear, introduce their understandable specifications and meaningful fixtures/examples together. Maintain SudoLang/behavior specifications, implementation, fixtures, docs and compatibility in the same change. Do not generate a speculative complete framework or a second generic cognition protocol.

A dedicated source connector should be a small separate work item once justified. An interface label is not evidence of live API access, a tested failure mode or supported capacity.

## Acceptance and first-release scope

The first advertised subset needs an actual path from an application brief to obtained evidence, accepted intake, real cognition and the correctly reported saved result. Retain allowed evidence and actual host/task receipts.

Review source grounding, omissions/uncertainty and whether the result addresses the intended goal separately from mechanical correctness. Fixtures can verify mechanics but cannot be relabelled live collection or actual cognition.

Required cases for each supported route include: inaccessible/partial source; repeated and changed evidence; unsuccessful search/missing input; finite bounds/cancel; interruption and unknown delivery/publication; and recovery without duplicate completed work. Keep pending input, prior citations/results and app permissions intact.

Only claim platforms, source types, client interfaces and save/resume routes actually exercised. An unavailable hosted route does not block a declared supported local subset, but cannot be advertised as working.

Setup/release/upgrade instructions must match the implemented scope and preserve private app/curator/host data. No automatic provider change, memory reset, deployment, schedule or cognizer promotion is part of creating or completing this plan.

## Definition of done

The tracker can close when the selected shared routines have been used back in Research Notebook, the agreed second meaningful use has tested the abstraction, and a fully accepted useful release has accurate scope, evidence, documentation and maintenance expectations.

Complete work is measured by demonstrated behavior and reduced duplication, not the number of connectors, a framework choice or a filled-in learning template.
