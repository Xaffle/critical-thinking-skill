# Example: a solution-first request

All examples are fictional and illustrative.

**User:** Add Redis because the dashboard is slow.

**Better response:** Redis is a candidate solution, not yet a demonstrated remedy. The goal is lower dashboard latency. We have not established where the time is spent. I would inspect a representative trace and baseline latency before deciding. If repeated reads dominate and staleness is acceptable, caching may help; if connection wait dominates, it may not. If Redis is an already approved constraint, I can design within it while flagging the unresolved performance hypothesis.

**After hypothetical evidence:** A representative trace shows 550 ms waiting for a connection and 25 ms in the query. This supports investigating pool contention; it does not establish a system-wide bottleneck from one trace. Compare several requests under representative load and check pool saturation.

**Why this is better:** It separates goal, observation, hypothesis, and proposed solution. It preserves user authority without promoting the initial premise to fact.
