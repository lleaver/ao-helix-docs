# Observability with NeMo Intake

When running agents in production, you'll want a way to see what your agent is doing, when, and with what tools. NeMo Intake helps you understand your agent's behavior by storing agent actions in a standardized database.

NeMo Intake stores agent actions in units called agent traces. Each trace represents an end-to-end agent response to a single query.

Each trace includes one or more spans. A span represents an individual agent action that occurs during a trace. For example, a trace might cover the agent's full set of actions when responding to the query, "what is NeMo Helix?" A span might cover one of those actions, such as the agent's web search for the phrase "NeMo Helix."

## Getting Started with Observability

NeMo Intake stores traces from your agent. In order to use Intake, you first need to configure your agent to emit traces. 

You can use [NeMo Relay library](https://github.com/nvidia/nemo-relay) with most common agent harnesses. Find instructions for using NeMo Relay in [its documentation](https://docs.nvidia.com/nemo/relay/latest/about-nemo-relay/overview). 

NeMo Intake can ingest traces in the following formats:

| Format | Description | Best For | Contains `agent_name` field |
| :--- | :--- | :--- | :--- |
| ATIF | Complete agent trajectories with ordered steps and tool interactions. Used for Harbor evaluations | Recommended for agent optimization and evaluation | yes |
| OTLP | Live spans sent over HTTP/protobuf using OpenInference or OpenTelemetry GenAI conventions | Observing activity during an ongoing run | not by default |
| Chat Completions | Captured OpenAI-compatible model requests and responses. Each record represents one model interaction| When full agent tracing is unavailable | no |
| Direct Spans | Normalized JSON spans, including historical imports from MLflow, LangSmith, Phoenix, and Braintrust | When you have existing telemetry in a third-party format | not by default |

Note: The Analyst, part of the [Agent Optimization workflow](../Optimize%20an%20Agent/About-Optimization.md), can only use traces with an `agent_name` field. ATIF format populates this field automatically. OTLP and Direct Spans require an explicitly configured `gen_ai.agent.name`, `llm.agent.name`, or `agent.name` attribute, which Intake then automatically maps to `agent_name`. Chat Completions does not populate this field and is not suitable for use with Analyst.

## Ingesting Traces with NeMo Intake

NeMo Intake can either import saved traces, or ingest live traces from your agent.

### Import Saved Traces

To ingest saved traces, use the `nemo intake ingest` CLI command:

```bash
nemo intake ingest <format> create --input-file <filename> --workspace default
```

Replace <format> with your trace format (atif, chat-completions, or spans), and <filename> with the json file in which your traces are stored. 

### Ingest Live Traces

NeMo Intake supports ingesting live traces through dedicated HTTP endpoints. 

Assuming the default BASE_URL of http://127.0.0.1:8080 and WORKSPACE of default, the respective endpoints are:

| Format | Endpoint | Payload Format | 
| :--- | :--- | :--- |
| ATIF | `http://127.0.0.1:8080/apis/intake/v2/workspaces/default/ingest/atif` | JSON |
| OTLP | `http://127.0.0.1:8080/apis/intake/v2/workspaces/default/ingest/otlp/v1/traces` | HTTP/protobuf |
| Chat Completions | `http://127.0.0.1:8080/apis/intake/v2/workspaces/default/ingest/chat-completions` | JSON |
| Direct Spans | `http://127.0.0.1:8080/apis/intake/v2/workspaces/default/ingest/spans` | JSON |

Configure your instrumentation or exporter to send the appropriate payload to the matching endpoint. OTLP requires HTTP/protobuf. All other endpoints accept JSON matching their request schemas.

### Viewing Traces

To check that traces are successfully being stored in Intake, view traces in NeMo Studio, or use the CLI.

Traces appear in [NeMo Studio](../Get%20Started/NeMo-Studio.md) under the Observability/Traces window. Use the Trace Runs tab to view traces and the Spans tab to view Spans. 

![NeMo Studio Traces Window](../assets/studio_traces_empty.png)

You can also use the `nemo intake` CLI command to print a list of trace names (and what workspace they are stored in.)

```bash
nemo intake traces list
```

If traces are being successfully ingested, you will see a table like the following:

```text
┏━━━━━━━━━━━━━━━━┳━━━━━━━━━━━┓
┃ name           ┃ workspace ┃
┡━━━━━━━━━━━━━━━━╇━━━━━━━━━━━┩
│ LangGraph      │ default   │
│ LangGraph      │ default   │
│ method.analyze │ default   │
│ LangGraph      │ default   │
└────────────────┴───────────┘
```

### Trace Storage

NeMo Intake uses [ClickHouse](https://clickhouse.com/docs/get-started/about/intro) on the backend to store traces. By default, traces expire at 90 days past their start time. 
