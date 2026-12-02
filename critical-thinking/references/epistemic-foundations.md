# Epistemic foundations

Use when a conclusion depends on the status of knowledge, especially across sessions.

## Classify without conflating

- **Observation:** a recorded event or measurement under stated conditions. Example: a trace shows 220 ms of queue wait on one request.
- **Fact:** a sufficiently established claim for the decision's scope; still revisable if source or context changes.
- **Assumption:** a premise accepted provisionally for a decision; record how it could fail.
- **Hypothesis:** a testable explanation or prediction.
- **Inference:** a conclusion derived from other claims; identify material premises and reasoning rule.
- **Preference/constraint:** a desired property or binding requirement; distinguish whose authority establishes it.
- **Decision:** a selected course of action, not evidence that its premises are true.
- **Unknown:** missing or conflicting information whose resolution may affect the decision.

A statement may have more than one role (an observed metric can support a factual claim). Separate role from assurance status. Use `unverified`, `supported`, `verified within scope`, or `contradicted`. Do not attach arbitrary confidence percentages. Describe confidence qualitatively in terms of evidence strength and failure conditions.

## Source assessment

Check provenance, measurement conditions, version, access, relevance, freshness, independence, and contradictions. A specification establishes intended behavior; source code establishes implementation logic at the inspected revision; a runtime observation establishes behavior in its observed environment. These can conflict legitimately. An agent summary is a lead, not independent primary evidence. Multiple reports derived from the same source do not count as independent corroboration.

## Dependency and revision protocol

For material claims use IDs such as `C-001`; assumptions `A-001`, decisions `D-001`, evidence `E-001`, requirements `R-001`, verifications `V-001`. Record dependencies explicitly (e.g., D-003 depends on A-002 and C-006). On contradictory evidence: preserve the old record, attach the new evidence, change claim status, traverse dependent decisions and verification plans, mark them stale, and identify the smallest remediation. Do not assert a dependency has been checked unless inspected. Resolve disagreements by differentiating source scope and obtaining discriminating evidence rather than counting votes.

Use [the assumption register](../templates/assumption-register.md), [evidence registry](../templates/evidence-registry.md), and [decision record](../templates/decision-record.md) where durable tracking is warranted.
