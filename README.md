# Critical Thinking Skill

An Agent Skills-format skill for human–agent collaboration in project discovery, architecture, implementation, debugging, and review. It aims to improve epistemic reliability: the correctness of the understanding on which engineering decisions depend, not merely the apparent success of execution.

## Install and activate

Copy the entire [`critical-thinking`](critical-thinking/) directory into a skill directory recognized by your agent (for example, `.agents/skills/` where supported). Follow your host's installation and activation instructions. Read [`SKILL.md`](critical-thinking/SKILL.md) directly if your host does not support skill discovery. Explicitly request `critical-thinking` when reviewing a consequential decision. For continuous coverage, add the following to your project-level instructions:

> Apply the critical-thinking skill when framing problems, making consequential decisions, encountering conflicting evidence, or claiming completion. Use risk-proportionate depth; do not invent evidence or block routine reversible work.

This instruction is not a guarantee of automatic invocation. The host must provide the relevant context, tools, permissions, and persistence. No external service or runtime dependency is required by the skill itself.

## What's inside

- `SKILL.md`: mandatory operating rules, risk-based routing, and verification gates.
- `references/`: detailed reasoning and review methods, loaded only when relevant.
- `templates/`: optional durable project records and audit reports.
- `examples/`: illustrative applications, not factual reports of real projects.
- `evals/`: behavioral test cases and a comparative evaluation protocol.

## Quick start

Try: “Use critical-thinking to review this architecture. Separate established facts from assumptions, identify the highest-impact uncertainty, propose a discriminating test, and explain what the test would not establish.”

Or: “Apply critical-thinking to the current diff. Check whether implementation and tests actually preserve the approved design and invariants. Do not claim a test passed unless it was run.”

## Design principles

The skill combines cognitive ownership, hypothesis-driven investigation, source-grounded reasoning, proportional skepticism, design-to-implementation traceability, and bounded verification. It does not guarantee truth, replace domain expertise, or authorize actions outside the user's request.

The motivating essay is Addy Osmani, [Critical thinking when agents do the work](https://haowenji.com/articles/x-2116367635365695488). Its emphasis on deliberate thinking, avoiding cognitive surrender, and making verification meaningful motivates this skill. The protocol, state model, engineering gates, templates, and evaluations are original design extensions, not claims that the essay prescribes these exact mechanisms.

Skill packaging follows the [Agent Skills open format](https://agentskills.io/specification). Host-specific behavior and efficacy remain to be tested. See [`evals/README.md`](critical-thinking/evals/README.md) for the test plan.
