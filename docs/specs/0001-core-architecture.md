# Hyperopia — Core architecture v0.1
Status: evolving specification; 2026-12-07

## Purpose
Provide composable infrastructure for building reproducible long-horizon, heterogeneous multi-agent reinforcement learning environments. Support diverse policies, clocks, objectives, dynamic populations and mathematical formulations without requiring adopters to rewrite their existing systems.

## Agreed requirements
Normative MUST statements below represent architectural intent, not implemented guarantees.

| ID | Requirement |
|---|---|
| CORE-001 | Keep the core independent of any one game formulation, learner, simulator or inference backend. |
| CORE-002 | Preserve immutable committed event records; corrections append records. |
| CORE-003 | Permit dynamic world state and schema evolution under declared transition rules, preserving historical interpretation. |
| CORE-004 | Permit agent creation, removal and capability/policy changes with traceable identity and lifecycle. |
| CORE-005 | Preserve temporal and causal constraints without imposing a universal decision clock. |
| CORE-006 | Components must declare assumptions, requirements and capabilities; reject known incompatible compositions rather than silently coerce them. |
| CORE-007 | Support both bundled mathematical paradigms and externally packaged custom paradigms using the same extension contracts. |
| CORE-008 | Distinguish missing, unknown and inapplicable data; conditional applicability must not imply conditional integrity. |
| CORE-009 | Validate configuration compatibility, enforce runtime contracts and audit execution provenance. |
| CORE-010 | State reproducibility guarantees explicitly; event history alone is insufficient. |

## Proposed boundaries
- Core: event identity, contextual references, schema evolution and integrity contracts.
- Mathematical extensions: transition and observation semantics, time domains, objective semantics, compatibility and validation.
- Execution: schedulers, operations, synchronization and simulator adapters.
- Learning ecosystem: trajectory projections, reward/credit assignment, learners, distributed execution and policy adapters.

Interoperability does not require universal compatibility. A learner requiring synchronized joint actions must not silently consume asynchronous data without a validated conversion. Reference formulations may include POSGs, semi-Markov games, hierarchical and continuous-time games, and general-sum/economic game models. These are candidates, not a closed taxonomy or implementation commitment.

## Reproducibility
Capture relevant RNG state or streams, model/policy checkpoints, simulator and code versions, scheduling choices, external inputs and configuration. Declare exact replay, tolerance-based replay or statistical reproducibility as appropriate; do not claim any guarantee without validation.

## Open decisions
Time algebra, state representation, identity namespaces, concurrency/atomicity, distributed ordering, plugin packaging and discovery, compatibility constraint language, serialization/storage, and public API stability remain unresolved. No language/runtime, storage engine or license is selected here.

## Validation plan
Test incompatible component rejection, dynamic agent/state evolution, synchronous and asynchronous execution, and reproducibility claims against declared semantics. See traceability matrix for planned tests; none implemented yet.
