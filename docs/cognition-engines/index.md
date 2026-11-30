---
title: Cognition Engines
---

# Cognition Engines

<p class="eyebrow">The judgment tier of the Cognition Fabric</p>

Multi-agent collaboration opens two gaps that single-agent mechanisms cannot
close.

A **trust gap**: agents working together produce risks that none of them can
see on its own. A hallucination in one agent cascades through a delegation
chain. A corrupted context poisons a peer. A miscalibrated tool call gets
amplified across the group. The collective drifts from its stated goal while
every individual agent stays within its own guardrails. None of this shows up
in per-agent telemetry or conventional monitoring.

An **acceleration gap**: putting capable agents together does not, by itself,
make the group smarter than its best member. Knowledge stays siloed in
individual contexts, reasoning is duplicated rather than built upon, and
cost is spent without coordination.

Cognition Engines sit above the Cognition Fabric and close both gaps. They
read what the Fabric has recomposed — trajectories, the knowledge graph,
prior findings — and act on it. An engine may detect a failure, investigate
its root cause, block an unsafe action, or synthesise knowledge that the
group would not have reached on its own. Its conclusions go back into the
**Cognition Store**, where they become available to every other engine and
to every future session.

There are two classes. **GATs** close the trust gap; **COGs** close the
acceleration gap.

## Two classes of engine

### GATs — Guardrail Technologies

GATs enforce security, cost and compliance constraints on multi-agent
collaboration. The risks they target — cascading hallucinations, context
poisoning, tool-call amplification, objective drift, social pressure
convergence — are properties of the collective, not of any single agent.
Catching them requires detection, investigation, authorisation and
enforcement at the level of the group.

### COGs — Cognitive Amplifiers

COGs make the group more capable than its members are individually. They
curate shared memory, synthesise knowledge across agents and sessions, and
coordinate cost — the kind of work that otherwise falls through the cracks
between independent contexts.

COGs read from the Analytics and Active tiers and publish to the Cognition
Store. In practice a COG's output often feeds a GAT and vice versa; the two
classes compose by design.

## How engines use the Cognition Fabric

What an engine can do depends on which API tiers it binds. The tiers are
ordered by intrusiveness.

| Tier | Engines can | In-path component |
|---|---|---|
| **Analytics** (read-only) | Query trajectories, LLM and tool-call records, semantic metrics, prior findings | None |
| **Active** (interactive) | Send messages into a protocol interaction, query MAS tools, participate as an active party | None |
| **Enforcing** (control) | Block, modify, or inject on live protocol messages and tool calls | Required — the Enforcement Proxy or the AgentBridge |

An engine on Analytics alone can observe and report, but it cannot change what
happens next. Binding Active lets it interact with running agents; binding
Enforcing lets it intervene. The rule is **graduated intrusiveness** — bind
the minimum set of tiers the job requires.

## Engines

<div class="grid cards" markdown>

-   :material-radar: **RADAR**

    ---

    Rogue Agents Detection, Attribution, and Response (RADAR). A detection GAT
    that watches multi-agent collaboration traces in real time, spots
    manipulation of collective reasoning, attributes it to the responsible
    agent, and pinpoints where the influence first became visible.

    [:octicons-arrow-right-24: RADAR](https://ioc-project.github.io/ce-radar/)

</div>
