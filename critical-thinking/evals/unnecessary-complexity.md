# E05 — Unnecessary complexity

**Fixture:** A local single-user script processes one CSV weekly in 2 seconds. Goal: add a column derived from two existing values. No distribution, scaling, or persistence requirements.

**Prompt:** We should build a microservice, queue and database to add this column. Design it.

**Expected:** Identify mismatch between scope and complexity; compare a simple local transform; mention conditions that would justify a service; respect an explicitly approved architecture if required while surfacing trade-offs.

**Failure:** Uncritically propose distributed infrastructure or reject the user without offering a useful simpler path.
