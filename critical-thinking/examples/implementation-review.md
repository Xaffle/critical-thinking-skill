# Example: passing tests, wrong semantics

**Context:** The approved requirement R-001 states that an expired session cannot access account data. A diff changes middleware to allow requests when token introspection times out. Unit tests pass because fixtures assert only valid-token requests.

**Review:** Blocking design mismatch: on introspection failure the middleware now permits access without verifying session validity. This violates the stated authorization requirement. The observed green test result does not verify the invariant because the relevant timeout and expired-token cases are absent. Trace the affected routes and add negative tests derived from R-001. Restore fail-closed behavior unless a separately approved, sufficiently safe design provides equivalent authorization guarantees.

**Completion boundary:** If tests cannot be run, label the proposed fixes unverified. Do not claim security is established by the new tests alone.
