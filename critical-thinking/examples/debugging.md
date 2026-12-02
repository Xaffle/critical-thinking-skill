# Example: causal debugging

**User:** The deployment caused memory growth; increase the memory limit.

**Initial response:** Memory growth after deployment is an observation, not yet a cause. Increasing the limit may be a temporary mitigation, not a root-cause fix. Compare request volume, heap versus resident memory, object retention, cache growth, and revision changes. Hypotheses: a leak, bounded cache warm-up, or changed workload. Define a controlled reproduction and a steady-state decision rule.

**Hypothetical update:** Under constant load, retained object count grows monotonically across repeated garbage collections; reverting one revision eliminates the growth in the same environment. This supports a revision-related retention mechanism, but does not uniquely identify the faulty object or prove the production fix. Inspect retention paths and validate a corrected revision against the same workload.

**Decision:** If immediate mitigation is necessary, state its limits, resource costs, and rollback trigger. Do not mislabel mitigation as causal resolution.
