# Evidence and verification

## Define the claim before the check

For each consequential claim state: target behavior or property, scope, acceptance criterion, source of expected outcome, actual method, environment/version, result, and limitation. Prefer acceptance criteria derived from requirements, contracts, or independent oracles rather than copying current implementation behavior into tests. Where feasible, demonstrate a negative control or mutation that the test would catch.

A build proves compilation for the built target; a unit test checks its assertions under its fixtures; integration tests cover selected interactions; performance tests apply to the observed workload and environment; a review finds issues within the review's scope. None proves all correctness. Formal verification proves a property of the modeled system under stated assumptions, not arbitrary properties of deployment.

## Report accurately

Execution status: `pass`, `fail`, `not run`, or `blocked`. Claim status: `unverified`, `supported`, `verified within scope`, or `contradicted`. A blocked test leaves the claim unresolved unless other evidence establishes it. Quote or link actual outputs when available. Report environmental and coverage limitations, negative/boundary cases, and residual risk. Do not imply access, successful execution, test coverage, or independent review without evidence.

If an unexpected result appears, distinguish implementation failure, faulty test oracle, missing precondition, flaky infrastructure, or a wrong model. Investigate rather than deleting the test or relabeling the failure. If the agent lacks tools, provide reproducible commands or an actionable verification plan and explicitly say they were not executed.

Use [verification report](../templates/verification-report.md) for significant completion claims.
