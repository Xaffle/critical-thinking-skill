# Example: invalidate dependent decisions

**Initial record:** A-001 assumes the external billing API supports idempotency keys. D-001 chooses automatic retries based on A-001. R-001 requires at most one charge per logical payment. V-001 tests a mock that deduplicates requests.

**New evidence:** The vendor contract for the deployed endpoint explicitly does not support idempotency keys. A-001 is contradicted for this endpoint. The mock is not an independent oracle for vendor behavior.

**Better response:** Mark D-001 and V-001 as needing review, not as independently disproven. Suspend retry behavior that can create duplicate charges. Revisit the payment state model, reconciliation strategy and external contract; identify a controlled verification method without real charges. Preserve the original decision record and link the replacement. Notify the user that earlier assurance no longer applies.
