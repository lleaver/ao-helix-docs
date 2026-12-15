# Analyze Traces and Extract Insights

The Analyst agent reviews agent traces, stored in NeMo Intake, to extract Insights about your agent's performance and failure patterns. 

```text
+-----------------------+          +---------------------------------+        +--------------------------+
|        INTAKE         |          |          ANALYST AGENT           |       |         INSIGHTS         |
|                       |          |                                  |       |                          |
|  Agent traces         |<---------|  uses default and fast models    |------>|  Recurring failure       |
|  Feedback annotations |  queries |  configured by nemo setup        | saved |  patterns backed by      |
|  Evaluator scores     |          |                                  |       |  trace IDs               |
+-----------------------+          +--------------------------------- ┘       +--------------------------+
                                           ^
                                           |
                                Any existing insights, optional Ethos.md
```

## Getting Started

Before running the Analyst agent, you'll need a set of traces stored in [NeMo Intake](../Set%20Up%20Agents/Observability.md). These traces should be generated with representative prompts, so that you can measure your agent's performance on real user tasks. If possible, use traces from a production deployment. 

The Analyst agent can be used through the CLI. To view the full list of available commands, run:

```bash
nemo agents analyst --help
```

## Running the Analyst

To run the analyst with a specific agent, create a new file optimizer.yaml on your local machine. Analyst uses optimizer.yaml to read specifications for your job.

The minimal optimizer.yaml require to run the Analyst looks like:

```yaml
agent: <agent-name>
```

where agent-name is the name used to identify your agent in your Intake traces.

Before running a job, use the following command to check that all components are accessible. 

```bash
nemo agents analyst doctor
```

The command checks that you have configured models, NeMo Helix is reachable, you have created an optimizer.yaml, and also checks for an optional ETHOS.md file.

When `nemo agents analyst doctor` completes successfully, you're ready to start a job.

```bash
nemo agents analyst run
```

