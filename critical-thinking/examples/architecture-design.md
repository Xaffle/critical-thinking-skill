# Example: architecture and ownership

**User:** Replace the synchronous order service with a message queue so it becomes more reliable.

**Better response:** Clarify which reliability property is failing: acceptance during transient outages, eventual fulfillment, or duplicate prevention. Asynchronous processing changes the completion contract and may introduce retries, duplicate delivery, ordering issues, and operational overhead. Compare a bounded synchronous retry strategy with a queue-backed design under the same failure and latency requirements. If durable acceptance is required during downstream outages, a queue is a plausible option; if immediate confirmation is mandatory, a queue alone is insufficient.

**Model and decision:** Record the invariant “a logical order must not be fulfilled twice.” Define persistence before acknowledgment, idempotency, retry/dead-letter behavior and recovery. Validate failure between processing and acknowledgment and concurrent duplicate delivery. Keep final fulfillment distinct from acceptance. Ask the owner to choose the user-visible contract before committing to a material change.

**Verification boundary:** A queue integration test proves the tested delivery path, not end-to-end reliability or all duplicate scenarios. Do not claim reliability improved without relevant evidence.
