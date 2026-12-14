# NeMo Helix

NeMo Helix runs as a set of services, accessible through CLI, Python SDK or REST APIs, or through the NeMo Studio web UI. It's deliberately designed to be modular, meaning it can be used with all services, or a subset of services, depending on what Helix capabilities you need for your workflow.

By default, NeMo Helix is installed with all plugins and services included. The following diagram shows the architecture of a NeMo Helix installed with default values:

# Architecture Diagram

```text
 Interfaces             Core Functionality                                     External
┌──────────────────┐   ┌────────────────────────────────────────────────────┐
│ ┌──────────────┐ │   │ ┌─────────────────────────┐                        │   ┌────────────────────────┐
│ │ command line │─┼──▶│ │ services:               │  ┌───────────────────┐ │   │ local files, datasets, │
│ │ interface    │ │   │ │  nemo agents            │  │ files, datasets,  │◀┼──▶│ agent source code,     │
│ │ (CLI)        │ │   │ │   └ experimentalist ────┼──┼───────────────────┼─┼──▶│ generated markdown     │
│ └──────────────┘ │   │ │  nemo data-designer     │  │ secrets, entities │ │   └────────────────────────┘
│ ┌──────────────┐ │   │ │  nemo guardrail         │  └───────────────────┘ │
│ │ Python SDK / │─┼──▶│ │  nemo auditor           │  ┌───────────────────┐ │   ┌────────────────────────┐
│ │ REST API     │ │   │ │  nemo anonymizer        │  │ models            │─┼──▶│ cloud-hosted models    │
│ └──────────────┘ │   │ │  nemo evaluator         │  └───────────────────┘ │   │ local models           │
│ ┌──────────────┐ │   │ │  nemo customization     │  ┌───────────────────┐ │   └────────────────────────┘
│ │ NeMo Studio  │─┼──▶│ │  nemo insights          │  │ jobs              │ │
│ └──────────────┘ │   │ │  nemo safe-synthesizer  │  └───────────────────┘ │
└──────────────────┘   │ │  nemo intake            │                        │
                       │ │   └ experiments         │                        │
                       │ │  nemo iron-swarm        │                        │
                       │ └─────────────────────────┘                        │
                       └────────────────────────────────────────────────────┘
```
