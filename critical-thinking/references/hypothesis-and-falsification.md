# Hypothesis and falsification

## Construct a useful test

State the observation, leading hypothesis, mechanism, prediction, alternative hypothesis, discriminating observation, and decision rule. Define what would lower confidence before examining the results. Prefer tests that distinguish competing explanations, not tests that merely reproduce a symptom.

For example: a slow endpoint could be caused by database execution, connection queueing, or response serialization. Measure exclusive spans and resource wait; compare controlled runs with similar load and request mix. If queueing dominates while query execution remains unchanged, a query cache is not yet justified. Measurement artifacts or shared causes remain possible; a single trace is not a population estimate.

## Execution and revision

Use a cheap informative probe first; control confounders where possible; collect baseline and comparison evidence; avoid destructive experiments unless authorized. Report the exact scope of the observation. If predictions fail, revisit the hypothesis, auxiliary assumptions, measurement instrument, and environment. Do not rescue the favored hypothesis with unfalsifiable exceptions. If results cannot distinguish options, say so and choose the next informative measurement.

Not all design judgments are empirically falsifiable (e.g., product values). For these, make the underlying trade-off explicit and test consequences or consistency rather than pretending a preference is a scientific hypothesis.
