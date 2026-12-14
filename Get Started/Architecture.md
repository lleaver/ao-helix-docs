# NeMo Helix Architecture

NeMo Helix runs as a set of services. You interact with these services through the command line interface (CLI), Python SDK, REST APIs, or through the NeMo Studio web UI. 

## Architecture Diagram

The following diagram shows a standard installation of NeMo Helix.

```text
Interfaces                 NeMo Helix                                      External
┌──────────────────┐      ┌──────────────────────────────────────────────┐
│                  │      │ Capabilities                                 │
│ CLI              │      │ ┌──────────────────────────────────────────┐ │
│                  │      │ │ Agents                                   │ │
│ Python SDK       │─────▶│ │   └ Experimentalist                      │ │
│                  │      │ │ Data Designer        Evaluator           │ │
│ REST APIs        │      │ │ Auditor              Anonymizer          │ │
│                  │      │ │ Guardrails           Insights / Analyst  │ │
│ NeMo Studio UI   │      │ │ Customization        Optimization        │ │
│                  │      │ │ Deployments          Switchyard          │ │
└──────────────────┘      │ │ Intake                                   │ │
                          │ │   └ Experiments                          │ │
                          │ │ Safe Synthesizer*                        │ │
                          │ └──────────────────────────────────────────┘ │
                          │                       │                      │
                          │ Shared services       ▼                      │
                          │ ┌──────────────────────────────────────────┐ │
                          │ │ Auth                                     │ │
                          │ │ Files / datasets    Entities    Secrets  │◀┼──▶ Local files, datasets,
                          │ │ Jobs                Models               │ │    agent source code, and
                          │ └──────────────────────────────────────────┘ │    generated artifacts
                          │                       │                      │
                          │                       ▼                      │
                          │ ┌──────────────────────────────────────────┐ │
                          │ │ Inference Gateway                        │─┼──▶ Cloud-hosted models
                          │ └──────────────────────────────────────────┘ │    Local model servers
                          └──────────────────────────────────────────────┘
```
