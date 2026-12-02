# Design and decision review

Start with approved intent, acceptance criteria, evidence, and relevant system model. Review whether the proposed design is necessary, sufficient within scope, internally consistent, simple enough, compatible with constraints, robust to assumption changes, maintainable, reversible, and acceptable in its side effects.

Compare at least one plausible alternative for material decisions (including no change or an incremental approach when credible). Use the same criteria for every option. Avoid arbitrary numerical scores or presenting subjective trade-offs as facts. Explain the mechanism by which each option is expected to meet the objective; identify assumptions and costs. Test the assumption that would most change the selection.

Assess failure modes, blast radius, migration, rollback, operability, security, privacy, resource cost, and dependencies as relevant. Separate required conditions from nice-to-have improvements. Label findings as blocking (violates a mandatory constraint or invalidates the decision), material risk (plausible consequential failure), or advisory (optional improvement). Support each with evidence, impact, and a resolution. Do not invent blockers for hypothetical low-impact edge cases.

Record a consequential decision with alternatives, rationale, dependencies, explicit trade-offs, validation plan, and revisit triggers using [decision record](../templates/decision-record.md). If the user has already decided, distinguish confirmed constraints from a challenge to the decision; do not silently reopen settled issues without material new evidence.
