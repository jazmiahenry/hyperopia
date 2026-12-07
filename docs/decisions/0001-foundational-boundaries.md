# ADR 0001 — Foundational boundaries
Date: 2026-12-07. Status: architectural direction agreed; concrete implementation pending.

Context: Hyperopia is intended for diverse external research and engineering codebases. A single fixed game model would unnecessarily constrain users.

Decision: adopt a small contract-oriented core, extensible mathematical/execution layers, immutable historical events, and explicit compatibility. Dynamic entities are allowed under stable integrity rules. Long-running operations have linked immutable milestone events; retrospective causal knowledge is appended.

Alternatives discussed: semi-Markov games with event execution; macro-action POSGs with hierarchical execution; continuous-time games with discrete events; multi-rate clocks with synchronization; mathematical-model-agnostic execution. Adopt model-agnostic extensibility as the direction, without excluding the other approaches as extensions. No particular scheduler, mathematical model or macro-action API is mandated yet.

Consequences: compatibility validation and versioned semantics become first-class requirements. Cross-extension conversions need explicit validity contracts. Exact replay cannot be presumed. See specifications for unresolved design questions.
