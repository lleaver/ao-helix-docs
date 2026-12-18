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

