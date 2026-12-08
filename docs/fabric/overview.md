---
title: Cognition Fabric
---

# Cognition Fabric

<p class="eyebrow">The shared memory and sensing layer of the IoC architecture</p>

Cognition Fabric provides the infrastructure for observing and governing
multi-agent systems. It connects those systems to Cognition Engines so the
engines can understand what happened, share what they learned, and act on
what they find.

The **core Cognition Fabric services** manage which engines serve each system
and define the interfaces those engines use. These interfaces are designed to
let engines examine past activity, engage directly with a running system, and
make enforcement decisions for live interactions.

**SCOPE** reconstructs what happened across agents and turns that activity into
evidence and insights. The **Cognition Store** lets engines publish and retrieve
findings, so one engine can build on what another has learned. The **Enforcement
Proxy** applies engine decisions to the live interactions it mediates, and
Cognition Fabric records those decisions for review.

## Documentation

<div class="grid cards" markdown>

-   :material-layers: **Cognition Fabric**

    ---

    Core services, Cognition Store, Enforcement Proxy, and the quickstart for
    integrating Cognition Engines.

    [:octicons-arrow-right-24: Cognition Fabric documentation](https://ioc-project.github.io/cognition-fabric/)

-   :material-eye-outline: **SCOPE**

    ---

    Ingestion, trajectory recomposition, the knowledge graph, and the analysis
    that turns traces into evidence and insights.

    [:octicons-arrow-right-24: SCOPE documentation](https://ioc-project.github.io/scope/)

</div>
