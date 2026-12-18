# Analyze Traces and Extract Insights with Analyst

The Analyst reviews agent traces and metadata stored in NeMo Intake to extract Insights about your agent's performance and failure patterns. 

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

## Prerequisites

Before running the Analyst, you'll need a set of traces stored in [NeMo Intake](../Set%20Up%20Agents/Observability.md). These traces should be generated with representative prompts, so that you can measure your agent's performance on real user tasks. If possible, use traces from a production deployment of your agent. 

An optional Ethos.md provides the Analyst information about your agent's intended behavior. The Analyst does not require this file, but completing it may result in more targeted Insights. To view the structure of an Ethos.md file, see [Ethos Structure](Ethos-Structure.txt).

The Analyst requires an `optimizer.yaml` specification file to configure your job. Create an `optimizer.yaml` file in the directory where you’ll run the Analyst. The minimal `optimizer.yaml` required to run the Analyst sets `agent` to the `agent-name` used to identify your agent traces in NeMo Intake.

```yaml
agent: <agent-name>
```

## Running the Analyst

Use the CLI to run the Analyst agent. To view the full list of available commands, run:

```bash
nemo agents analyst --help
```

Before running a job, use the following command to check that all components are accessible. 

```bash
nemo agents analyst doctor
```

The command checks that you have configured models, NeMo Helix is reachable, you have created an optimizer.yaml, and also checks for an optional Ethos.md file.

When `nemo agents analyst doctor` completes successfully, you're ready to start a job. By default, the output is saved as NeMo Helix Dataset. Use the --insights-file-output flag to additionally save an output file to your machine.

```bash
nemo agents analyst run --insights-file-output .nemo-optimizer/insights.yaml
```

## Using Analyst Output

When the Analyst run is complete, it will generate Insights. If Analyst doesn't find any errors, it may generate zero Insights. It may also update an existing Insight instead of creating a new Insight. In total, it will generate no more than three Insights.

If you specified an output file, open that file onto view your saved Insights.

You can also view Insights with NeMo Studio, by clicking on the Insights tab.

![NeMo Studio Insights Window](../assets/studio_insights.png)

Insights can also be accessed using the REST API. The following command uses the default BASE_URL, "http://127.0.0.1:8080", and WORKSPACE, "default".

```bash
curl --fail-with-body \
  "http://127.0.0.1:8080/apis/insights/v2/workspaces/default/insights"
```
This prints Insights in your command line, in JSON format.