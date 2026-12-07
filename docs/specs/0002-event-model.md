# Hyperopia — Event model v0.1
Status: evolving specification; 2026-12-07

## Scope
An event is a committed historical record, not necessarily a learning transition. A long-running operation is represented by related immutable events rather than a mutable event record. Mathematical extensions construct valid transitions and experience views from execution history.

## Normative requirements
| ID | Requirement |
|---|---|
| EVT-001 | Committed events are immutable; corrections and newly discovered relationships append new records. |
| EVT-002 | Distinguish trigger/attempt, start, progress, completion, failure and cancellation where applicable. Support repeated milestones and overlapping operations. |
| EVT-003 | Distinguish occurrence, observation, interaction availability and effective consequences; do not collapse these into one timestamp. |
| EVT-004 | Preserve branching, concurrent and converging dependencies, including delayed and indirect effects. |
| EVT-005 | Support retrospective causal assertions with attribution time, evidence, provenance, epistemic status and uncertainty; distinguish recorded dependencies from inferred or experimentally supported causal claims. |
| EVT-006 | Represent observability, accessibility, authorization and operational readiness separately, scoped to agents/resources and relevant times. |
| EVT-007 | Preserve applicable historical entity, capability, state/schema and policy versions where required. |
| EVT-008 | Bind events to their applicable mathematical and execution semantics; extensions can require additional typed data. |
| EVT-009 | Required information must not silently disappear. Validate missing, unknown and inapplicable separately, rejecting records or projections when required semantics cannot be satisfied. |
| EVT-010 | Retrospective knowledge must not leak into historical agent observations or decisions. |

## Proposed logical schema (not a wire format)
Universal envelope candidates: event_id, event_type, schema_version, execution_context_ref, immutable typed payload. Operation references, entity versions, temporal coordinates, dependency edges and extension metadata are typed/contextual requirements rather than universally mandatory flat fields. Context must resolve the applicable versioned semantics. Whether a recording sequence, timestamp or clock identifier is mandatory is unresolved.

Proposed record families:
- Operation milestone: operation reference, milestone kind, relevant temporal coordinate, outcome where applicable.
- Information or access change: agent/resource scope, property, value, effective time, evidence and provenance.
- Entity/state change: entity references and applicable versions, transition reference and effective time.
- Causal assertion: source and target event references (potentially sets), assertion time, evidence references, attribution method, epistemic status and uncertainty representation.
- Correction: superseded record reference, correction payload, reason and provenance.

These are illustrative logical shapes, not finalized APIs. An event can affect several dimensions; linked records must share resolvable references and preserve their semantic distinctions. Define validation at operation, record and projection boundaries rather than relying on optional logging.

## Example: browser operation
Trigger -> attempted launch -> started -> resource observed by agent A -> operationally ready -> authorized/accessible to A -> interactions -> closed. Milestones need not occur in that exact order; observation and authorization can precede readiness, differ per agent, or change repeatedly. Later evidence may link a browser interaction to a downstream outcome. Append the causal assertion at discovery time without rewriting the earlier history or injecting it into the agent's prior information set.

## Temporal and causal considerations
Do not equate storage order, physical time, simulation time, decision epochs or causal order. Concurrent events may be incomparable. The active formulation must define valid temporal comparisons and discount/transition semantics. Recorded execution dependencies are not proof of counterfactual causation. Retrospective assertions are versionable knowledge, not changes to historical execution.

## Validation and unresolved design
Test delayed readiness, denied access despite observation, cancellation, overlapping operations, dynamic identities, late causal evidence, and incompatible projections. Open: time representation and clock domains; atomic multi-record commits; lifecycle state machines; cross-run references; causal assertion revision/conflict handling; uncertainty representation; schema migrations; incomplete external observations; distributed delivery/idempotency; performance and retention. No implementation or mathematical proof yet.
