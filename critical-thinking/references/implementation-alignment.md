# Design–implementation alignment

Trace intent → requirement → design decision → implementation → verification. Establish the approved baseline and current revision before review. Inspect the actual diff and relevant code paths; an agent's summary is not a substitute. For each material requirement or invariant, identify the implementation mechanism and relevant verification.

Check behavior, contracts, state, error paths, authorization, data integrity, configuration defaults, migration, and backward compatibility where applicable. Look for semantic deviations hidden behind matching names or superficial tests. Distinguish unrelated pre-existing defects from regressions introduced by the change. Do not expand the requested scope without approval.

If a mismatch is found, identify whether the implementation is wrong, the design is infeasible, the requirement is unclear, or the evidence is stale. Offer an implementation correction or a design revision; seek approval for material changes. Never weaken acceptance criteria, suppress failing tests, or add a workaround that violates an invariant merely to obtain a green build.

For a substantial change, record a compact traceability matrix: requirement/invariant ID, design decision, implementation location/revision, test or evidence ID, and status. Unmapped requirements are verification gaps, not automatically defects. Report checks not run and relevant downstream impact.
