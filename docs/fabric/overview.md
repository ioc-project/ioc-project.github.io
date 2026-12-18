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

## Enforcement Proxy

The Enforcement Proxy is the component that turns an engine's decision into
action on a live multi-agent system. It sits in the path of the interactions
you configure it to mediate, currently agent-to-agent (A2A) requests and Model
Context Protocol (MCP) tool calls. For each one it:

1. **Holds** the interaction and sends Cognition Fabric a reference to the
   activity (not the request body).
2. **Asks** Cognition Fabric for a decision. Cognition Fabric owns policy,
   context and Cognition Engine orchestration, so the proxy stays thin.
3. **Applies** the allow or block decision.
4. **Records** audit evidence, which Cognition Fabric stores for review.

If Cognition Fabric is unavailable or times out, the proxy blocks the request
by default. It ships in two flavors that share one mediation core: a
**Sidecar** built on Envoy, and an **OpenShell** adapter for sandboxed
applications. A setup CLI, `ioc-proxy-cli`, onboards an existing system from a
single YAML file.

The proxy only governs traffic that passes through it, so coverage depends on
how it is deployed. See the
[Enforcement Proxy documentation](https://ioc-project.github.io/enforcement-proxy/)
for the flavors, configuration and traffic-coverage limits.

## Documentation

<div class="grid cards" markdown>

-   :material-layers: **Cognition Fabric**

    ---

    Core services, Cognition Store, Enforcement Proxy, and the quickstart for
    integrating Cognition Engines.

    [:octicons-arrow-right-24: Cognition Fabric documentation](https://ioc-project.github.io/cognition-fabric/)

-   :material-shield-check-outline: **Enforcement Proxy**

    ---

    Applies engine decisions to live agent-to-agent and tool-call
    interactions, with the Sidecar and OpenShell flavors and the setup CLI.

    [:octicons-arrow-right-24: Enforcement Proxy documentation](https://ioc-project.github.io/enforcement-proxy/)

-   :material-eye-outline: **SCOPE**

    ---

    Ingestion, trajectory recomposition, the knowledge graph, and the analysis
    that turns traces into evidence and insights.

    [:octicons-arrow-right-24: SCOPE documentation](https://ioc-project.github.io/scope/)

</div>
