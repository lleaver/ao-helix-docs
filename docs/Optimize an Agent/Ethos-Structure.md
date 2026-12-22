Below is the expected structure of an ethos:

[note: if any section can't be answered, write _(none)_ ]

```text
---
schema_version: 1
name: agent-name
created_timestamp: ISO 8601 creation timestamp
author: Your name
---

# Ethos: agent-name

## Role
One-sentence description of the agent's purpose

## Purpose & Outcomes
Why the agent exists and the result it should achieve

## Scope
- Audience: Who uses it
- Categories: Specific types of tasks the agent should complete
- In scope: Supported tasks
- Out of scope: Excluded tasks

## Tools
Available tools and data sources, or `Prompt-only.`

## Harness
How the agent runs, calls tools, and manages context

## Behavior
Expected behavior, refusals, escalation, and accepted limitations

## Principles
How to make judgment calls when explicit rules run out

## Success Criteria
What good outcomes look like

## Trade-offs
Hard gates and priorities when quality, latency, and cost conflict

## Constraints
Required limits on providers, data handling, cost, or approvals

## Evaluation Setup
How behavior is tested and what coverage is missing

## Metric Semantics
What potentially ambiguous scores or telemetry fields mean

## Change Scope
- System prompt: with-approval
- Notes: Name the approver here.

## Vision
Planned features not currently implemented

## Open Questions
What remains unresolved?

```