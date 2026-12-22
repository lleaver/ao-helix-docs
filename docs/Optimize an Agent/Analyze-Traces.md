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
                                Any existing insights, optional ETHOS.md
```

## Prerequisites

Before running the Analyst, you'll need a set of traces stored in NeMo Intake, in ATIF, OTLP, or Direct Spans format (with an `agent_name` field). For more information about traces in Intake, see [Observability](../Set%20Up%20Agents/Observability.md). If possible, use traces from a production deployment of your agent, so that you can measure your agent's performance on real user tasks. 

An optional ethos file provides the Analyst information about your agent's intended behavior. The Analyst does not require this file, but completing it may result in more targeted Insights. To view the structure of an ethos file, see [Ethos Structure](Ethos-Structure.md). 

- If a `README.md` file is present in the directory, and an `ETHOS.md` file is not present, the Analyst will treat `README.md` as the ethos.

The Analyst requires an `optimizer.yaml` specification file to configure your job. Create an `optimizer.yaml` file in the directory where you’ll run the Analyst. The minimal `optimizer.yaml` required to run the Analyst sets `agent` to the `agent_name` used to identify your agent traces in NeMo Intake.

```yaml
agent: <agent_name>
```
You can also, optionally, include a `workspace: <workspace-name>` field, to specify a workspace other than "default," and `ethos: <path-to-ethos-md>`, to specify an `ETHOS.md` file, in your `optimizer.yaml` file.

## Running the Analyst

Use the CLI to run the Analyst agent. To view the full list of available commands, run:

```bash
nemo agents analyst --help
```

Before running a job, run the following command to verify your setup. 

```bash
nemo agents analyst doctor
```

When the `doctor` command shows checkmarks next to all of the required elements for your setup, you're ready to start a job. By default, the output of an Analyst job is saved in NeMo Helix, where it is accessible through the Insights API. Use the `--insights-file-output` flag to additionally save a file containing generated Insights to your local machine.

```bash
nemo agents analyst run --insights-file-output .nemo-optimizer/insights.yaml
```

## Using Analyst Output

When the Analyst run is complete, it will generate Insights. If Analyst doesn't find any errors, it may generate zero Insights. It may also update an existing Insight instead of creating a new Insight.

If you specified an output file, open that file to view your generated Insights.

```bash
cat .nemo-optimizer/insights.yaml
```

Insights can also be accessed using the **REST API**. The following command uses the default BASE_URL, "http://127.0.0.1:8080", and WORKSPACE, "default".

```bash
curl --fail-with-body \
  "http://127.0.0.1:8080/apis/insights/v2/workspaces/default/insights"
```
This prints Insights in your command line, in JSON format.

You can also view Insights with **NeMo Studio**, by clicking on the Insights tab.

![NeMo Studio Insights Window](../assets/studio_insights.png)

Insights will automatically appear in the window as they are generated. Clicking on an Insight opens a window with additional information about that Insight.

![NeMo Studio Insights Window](../assets/studio-insights-populated.png)
