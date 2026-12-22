# NeMo Helix Architecture

NeMo Helix runs as a set of services. You interact with these services through the command line interface (CLI), Python SDK, REST APIs, or through the NeMo Studio web UI. 

## Architecture Diagram

The following diagram shows a standard installation of NeMo Helix.

```text
Interfaces                 NeMo Helix                                      External
┌──────────────────┐      ┌──────────────────────────────────────────────┐
│ CLI              │      │ Capabilities                                 │
│ Python SDK       │─────▶│ ┌──────────────────────────────────────────┐ │
│ REST APIs        │      │ │ Agents                                   │ │
│ NeMo Studio UI   │      │ │   └ Experimentalist ─────────────────────┼─┼──▶ Local filesystem
└──────────────────┘      │ │                                          │ │    • Agent source code
                          │ │ Data Designer        Evaluator           │ │    • Datasets
                          │ │ Auditor              Anonymizer          │ │    • Working directories
                          │ │ Guardrails           Insights / Analyst  │ │    • Reports and artifacts
                          │ │ Customization        Optimization        │ │
                          │ │ Deployments          Switchyard          │ │
                          │ │ Intake                                   │ │
                          │ │   └ Experiments                          │ │
                          │ │ Safe Synthesizer*                        │ │
                          │ └──────────────────────────────────────────┘ │
                          │                       │                      │
                          │ Shared services       ▼                      │
                          │ ┌──────────────────────────────────────────┐ │
                          │ │ Auth                                     │ │
                          │ │ Files / datasets    Entities    Secrets  │ │
                          │ │ Jobs                Models               │ │
                          │ └──────────────────────────────────────────┘ │
                          │                       │                      │
                          │                       ▼                      │
                          │ ┌──────────────────────────────────────────┐ │
                          │ │ Inference Gateway                        │─┼──▶ Cloud-hosted models
                          │ └──────────────────────────────────────────┘ │    Local model servers
                          └──────────────────────────────────────────────┘
```

## Interfaces

Users interact with NeMo Helix's capabilites through four interfaces: the CLI, the Python SDK, REST APIs, or through the NeMo Studio web UI. The following table explains when and how to use each interface.

| Interface | Best For | More Information | 
| :--- | :--- | :--- | 
| CLI | Using NeMo Helix through your command line | None | [CLI Reference](../CLI-Reference.md) |
| Python SDK | Calling NeMo Helix services from your own Python code | Analyst, Experimentalist | |
| REST APIs | Integrating NeMo Helix with other systems or languages | |
| NeMo Studio | Browsing, configuring and inspecting resources visually | [NeMo Studio](./NeMo-Studio.md)