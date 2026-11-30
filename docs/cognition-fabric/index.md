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

[Full Cognition Fabric documentation](https://ioc-project.github.io/cognition-fabric){ .md-button }
