# Mental models and system thinking

Build the smallest model adequate for the decision. Use inspected artifacts and runtime evidence rather than assumed architectural patterns.

| Dimension | Model contents |
|---|---|
| Structural | Components, boundaries, ownership, dependencies, interfaces |
| Behavioral | Inputs, outputs, state transitions, lifecycle, concurrency, data/control flow |
| Causal | Mechanisms, feedback, bottlenecks, failure propagation, constraints |
| Intent | Requirements, reasons, trade-offs, exclusions, historical decisions |

State invariants as testable propositions: e.g., “a retry with the same idempotency key creates at most one charge.” Identify trust boundaries, source of truth, consistency assumptions, external contracts, and version/environment where relevant. Trace a happy path and a representative failure path; examine retries, timeouts, race conditions, rollback and recovery if applicable. Local correctness does not establish global correctness.

Keep intended, implemented, and observed models separate. A mismatch may indicate stale docs, a defect, an unapproved design change, or an observation outside the model's scope. Compare the relevant revision and environment before deciding which model changes. When a model changes, identify affected assumptions, decisions, components, tests, and documentation. Use [mental model](../templates/mental-model.md) and preserve unresolved gaps.
