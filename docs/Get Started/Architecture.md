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

## Shared Services

Shared services provide the infrastructure that all NeMo Helix capabilities rely on, such as storing data, running jobs, and accessing models. Services can be accessed through Interfaces. 

| Service | Used For | CLI command | 
| :--- | :--- | :--- | 
| Auth | Authenticating users to a Helix instance. Off by default for local services. | `nemo auth --help` |
| Files/Datasets | Storing files, such as datasets, inside a Helix instance. | `nemo files --help` |
| Entities | Storing the records that other services create (workspaces, projects, models, etc) | Not directly exposed to users |
| Secrets | Storing secrets, such as API keys, securely in a Helix instance. | `nemo secrets --help` |
| Jobs | Running and tracking jobs in a Helix instance. | `nemo jobs --help` |
| Models | Registering models, adapters, model providers, and deployments in a Helix instance. | `nemo models --help` |
| Inference Gateway | Sending inference requests to local or cloud models through one OpenAI-compatible endpoint. | `nemo inference --help` |
