---
title: Cognition Fabric
---

# Cognition Fabric

<p class="eyebrow">The shared memory and sensing layer of the IoC architecture</p>

The Cognition Fabric is the infrastructure layer that sits above the agent
transport and below the Cognition Engines. It holds the contracts and memory
that make the system's understanding cumulative: findings written by one engine
become available to the next, and each session arrives enriched by what is
already established.

Its core function is recomposition. Where a single agent's telemetry records
only what that agent did, the Fabric recomposes the per-agent traces into one
execution model — a single multi-agent trajectory under one session identity —
and builds a knowledge graph of agents, tasks and concepts from it. The
analysis runs on that graph rather than on raw spans, and its output is a set
of named **Insights** traced back to the events that produced them.

!!! info "In preparation"
    This section is a placeholder. Full documentation for the Cognition Fabric,
    including the knowledge graph model, the tier API, and the Platform Engines,
    is being written.

[Full Cognition Fabric documentation](https://ioc-project.github.io/cognition-fabric){ .md-button }

## Components

<div class="grid cards" markdown>

-   :material-protocol: **Cognition Protocols**

    ---

    The protocol family that establishes and validates shared cognitive state
    across agents. **ACCORD** establishes shared intent; **CONCORD** resolves
    conflict.

    [:octicons-arrow-right-24: Cognition Protocols](https://ioc-project.github.io/cognition-protocols/)

-   :material-eye-outline: **SCOPE**

    ---

    Supplies the comprehension layer: ingestion, normalization, the multi-layer
    knowledge graph, and the analysis engines that convert traces into named
    cognitive failures.

    [:octicons-arrow-right-24: SCOPE](https://ioc-project.github.io/scope/)

</div>
