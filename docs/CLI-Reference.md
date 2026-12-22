# Using the NeMo Helix CLI

The NeMo Helix command line interface (CLI) uses the following format: 
`nemo [GLOBAL OPTIONS] COMMAND [ARGS]...`

For example, to list workspaces in JSON format, run:
```bash
nemo --output-format json workspaces list
```

Add `--help` after a command or subcommand to see its options. `nemo --help` displays all available commands. 

## Available Global Options:

| Option | Description | Values |
| :--- | :--- | :--- |
| `--base-url <URL>` | Override the API base URL for this command. | API URL |
| `--output-format`, `--output`, `-f <FORMAT>` | Choose how results are printed. | `table`, `json`, `yaml`, `markdown`, `csv`, `raw`, `code` |
| `--no-truncate` | Show full values in table, Markdown, and CSV output. | — |
| `--timestamp-format <FORMAT>` | Choose the timestamp format in table, Markdown, and CSV output. | `relative`, `iso8601` |
| `--verbose`, `-v` | Show verbose logs. Does not change data output. | — |
| `--agent-mode`, `-A` | Include extra context for coding agents. | — |
| `--no-telemetry` | Disable anonymous usage telemetry. | — |

## Available Top-Level Commands:

Setup

| Command | Description |
| :--- | :--- |
| `nemo setup` | Set up NeMo Helix: connect or start services, configure a provider, install skills. |
| `nemo auth` | Manage authentication for NeMo Helix. |
| `nemo services` | Run Helix services locally. |
| `nemo skills` | Install AI agent skills for NeMo Helix. |

Resources

| Command | Description |
| :--- | :--- |
| `nemo files` | Manage files. |
| `nemo inference` | Inference operations. |
| `nemo jobs` | Manage jobs. |
| `nemo models` | Manage models. |
| `nemo secrets` | Manage secrets. |
| `nemo workspaces` | Manage workspaces. |

Capabilities

| Command | Description |
| :--- | :--- |
| `nemo chat` | Start an interactive chat session with a model. |
| `nemo agent` | AI agent context and capability discovery. |
| `nemo plugins` | View installed plugins. |
| `nemo agents` | Plugin commands for agents. |
| `nemo data-designer` | Plugin commands for data-designer. |
| `nemo guardrail` | Manage guardrails. |
| `nemo auditor` | Plugin commands for auditor. |
| `nemo anonymizer` | Plugin commands for anonymizer. |
| `nemo evaluator` | Plugin commands for evaluator. |
| `nemo customization` | Plugin commands for customization. |
| `nemo insights` | Plugin commands for insights. |
| `nemo safe-synthesizer` | Plugin commands for safe-synthesizer. |
| `nemo experiments` | Manage experiments. |
| `nemo intake` | Intake operations. |

Help and Utilities

| Command | Description |
| :--- | :--- |
| `nemo docs` | Read NeMo Platform documentation. |
| `nemo wait` | Wait for resources to reach a desired status. |

## Detailed Command Reference (for Agent Optimization)

### nemo setup
*Set up NeMo Helix: connect to or start services, configure an inference provider, choose default and fast models, and install agent skills.*

`setup` has no subcommands. Run `nemo setup` with no options for an interactive setup.

| Option | Description |
| :--- | :--- |
| `--auto` | Run without prompts. Reads the provider and API key from environment variables. |
| `--workspace`, `-w <WORKSPACE>` | Target workspace. Default: `default`. |
| `--start-services` / `--no-start-services` | Start, or don't start, local platform services. |
| `--install-skills` / `--no-install-skills` | Install, or don't install, NeMo skills for coding agents. |
| `--skills-agents <AGENTS>` | Comma-separated list of coding agents to install skills for, for example `codex,cursor`. Default: all detected. |
| `--skills-scope <SCOPE>` | Where to install skills: `project` (this repo) or `user` (home directory). Default: `project`. |
| `--skills-from <SOURCES>` | Comma-separated list of skill sources. Default: all sources. |
| `--deploy-agent` / `--no-deploy-agent` | Deploy, or don't deploy, the demo calculator agent. |
| `--resume` | Retry a setup that was interrupted. |
| `--ready-timeout <SECONDS>` | How long to wait for the platform to be ready. Default: 240. |

### nemo services
*Commands for running NeMo Helix services locally.*

| Subcommand | Description |
| :--- | :--- |
| `run` | Run services in the foreground. Press Ctrl+C to stop. |
| `start` | Start services in the background. |
| `stop` | Stop running services. Add `--force` to stop services that are running in the foreground. |
| `restart` | Restart services with the same set of services as before. |
| `status` | Show the status of the services instance for the current directory. |
| `logs` | Show the last lines of the service log. Use `--path` to print the log file location, or `-n <LINES>` to show more lines. |
| `ls` | List all service instances on this machine. |
| `rm` | Remove a stopped instance's directory and logs. |
| `prune` | Remove all stopped instance directories on this machine. |

`status`, `stop`, `restart`, and `logs` find the instance that was started from the current directory or git repository. Run them from the same place where you started services.

### nemo agents
*Commands for managing and using agents within NeMo Helix.*

For Agent Optimization, use `nemo agents analyst` and `nemo agents experimentalist`. Run `nemo agents --help` for the other commands, which cover local runs, packaging, deployment, and evaluation jobs.

#### nemo agents analyst
Analyzes agent traces and records Insights about what the agent gets wrong.

| Subcommand | Description |
| :--- | :--- |
| `run` | Run the Analyst against a running NeMo Helix instance. |
| `doctor` | Check whether the current profile is ready for analysis. |

**`nemo agents analyst run` options**

| Option | Description |
| :--- | :--- |
| `--agent <AGENT>` | Name of the agent to analyze. |
| `--ethos <PATH>` | Path to the agent's ETHOS.md file. |
| `--workspace <WORKSPACE>` | Workspace to work in. |
| `--base-url <URL>` | Base URL of the NeMo Helix instance. |
| `--profile <PATH>` | Path to `optimizer.yaml`. Default: found by searching upward from the current directory. |
| `--insights-file-output <PATH>` | Also write Insights to this local YAML file. Insights are always stored on the platform first. Each run merges into the file. |
| `--verbose`, `-v` | Stream the Analyst's tool calls and reasoning to stderr. |

**`nemo agents analyst doctor` options**

| Option | Description |
| :--- | :--- |
| `--profile <PATH>` | Path to `optimizer.yaml`. Default: found by searching upward from the current directory. |
| `--base-url <URL>` | Base URL of the NeMo Helix instance to check. |

#### nemo agents experimentalist
Runs optimization experiments to improve an agent.

| Subcommand | Description |
| :--- | :--- |
| `run` | Run optimization for a baseline agent, from a local directory or a git source. |
| `doctor` | Check the Experimentalist setup: profile, artifacts, models, platform, and runtime. |
| `components` | List the components this install can resolve by name. |

**`nemo agents experimentalist run` options**

| Option | Description |
| :--- | :--- |
| `--agent <AGENT>` | Baseline agent: a local directory, or a git URL with an optional ref, for example `ssh://git@host/group/repo.git@main`. Optional when you use an Insight. |
| `--ethos <URI>` | URI of the agent's ETHOS.md file. |
| `--insight <INSIGHT>` | A local Insight file or a platform Insight ID. Default: `<profile-dir>/.nemo-optimizer/insights.yaml`, if it exists. |
| `--insight-id <ID>` | Selects one Insight from a local file that contains several. Matches an exact ID or title first, then treats a number as a zero-based index. |
| `--no-insight` | Don't use Insights, including the profile's Insight file. |
| `--profile <PATH>` | Path to `optimizer.yaml`. Default: found by searching upward from the current directory. |
| `--train-dataset <DATASET>` | Train dataset: a local path or a Harbor registry ref. Default: the value in the profile. |
| `--validation-dataset <DATASET>` | Validation dataset: a local path or a Harbor registry ref. Default: the value in the profile. |
| `--task-template <URI>` | Task template URI. Required with `--insight`. |
| `--experiment-dir`, `--output`, `-o <DIR>` | Local directory for experiment output. Default: `<profile-dir>/.nemo-optimizer/experiments/<timestamp>`. |
| `--workspace <WORKSPACE>` | Workspace for traces and run metadata. Default: the value in the profile. |
| `--base-url <URL>` | Base URL of the NeMo Helix instance. Default: `NMP_BASE_URL`, otherwise `http://localhost:8080`. |
| `--config <PATH>` | YAML or JSON configuration for the optimizer run. |
| `--framework-skills <DIR>` | Directory of framework skills to load into the optimizer agents. Can be repeated. |

**`nemo agents experimentalist doctor` options**

| Option | Description |
| :--- | :--- |
| `--insight <INSIGHT>` | Insight to check. Optional. |
| `--insight-id <ID>` | Selects one Insight from a local file that contains several. |
| `--profile <PATH>` | Path to `optimizer.yaml`. |
| `--base-url <URL>` | Base URL of the NeMo Helix instance. |

**`nemo agents experimentalist components` options**

| Option | Description |
| :--- | :--- |
| `--role <ROLE>` | Show only components with this role. |

### nemo insights
*Commands for running platform-side trace analysis that produces Insights, either on a schedule or on demand.*

| Subcommand | Description |
| :--- | :--- |
| `analysis enable` / `disable` / `status` | Turn periodic analysis on or off for an agent, or check whether it's on. |
| `analysis-runs create` | Submit an analysis run for an agent. |
| `analysis-runs list` | List analysis runs. |
| `analysis-runs get <NAME>` | Get one analysis run and the status of its job. |
| `analyze-job run` / `submit` / `explain` | Run the Analyst once for a single agent, either locally or on a cluster, or show the job's input and output schemas. |

**`nemo insights analysis-runs create` options**

| Option | Description |
| :--- | :--- |
| `--agent <AGENT>` | Name of the agent to analyze. Required. |
| `--workspace <WORKSPACE>` | Workspace the agent belongs to. Default: `default`. |
| `--base-url <URL>` | Base URL of the NeMo Helix instance. Default: `http://localhost:8080`. |
| `--default-model <MODEL>` | Model for analysis work. Default: the configured default model. |
| `--fast-model <MODEL>` | Model for summarizing context. Default: the configured fast model. |
| `--since <TIMESTAMP>` | Analyze only traces after this ISO-8601 time. |
| `--ethos <PATH>` | Path to the agent's ETHOS.md file. |
| `--evaluation-id <ID>` | Analyze only spans from one evaluation. |
| `--timeout-seconds <SECONDS>` | Timeout for the analysis job. |
| `--wait` | Wait until the run finishes. |
| `--poll-timeout <SECONDS>` | How long `--wait` waits before giving up. Default: 900. |
| `--poll-interval <SECONDS>` | Seconds between status checks when using `--wait`. Default: 5. |

### nemo intake
*Commands for ingesting traces into NeMo Helix and browsing traces, spans, and sessions.*

| Subcommand | Description |
| :--- | :--- |
| `ingest atif create` | Ingest traces in ATIF format. |
| `ingest chat-completions create` | Ingest traces in OpenAI Chat Completions format. |
| `ingest spans create` | Ingest raw spans. |
| `traces list` / `get` / `get-metrics` | List traces, get one trace, or get trace metrics. |
| `spans list` / `get` | List spans or get one span. |
| `sessions get` | Get a session. |
| `annotations create` / `list` / `get` / `delete` | Manage annotations on traces and spans. |
| `evaluator-results create` / `list` / `get` | Manage evaluator results. |

**`nemo intake traces list` options**

| Option | Description |
| :--- | :--- |
| `--workspace <WORKSPACE>` | Workspace to list traces from. |
| `--mode <MODE>` | How much detail to return: `summary`, `preview`, or `detailed`. |
| `--filter.agent-name <NAME>` | Show only traces from this agent. Other filters include `--filter.session-id`, `--filter.status`, and `--filter.evaluation-name`. |
| `--sort <FIELD>` | `started_at` or `-started_at`. |
| `--page`, `--page-size`, `--all-pages` | Control pagination. |

**`nemo intake ingest <format> create` options**

| Option | Description |
| :--- | :--- |
| `--input-file <PATH>` | Path to a JSON file of traces to ingest. Use `-` to read from stdin. |
| `--workspace <WORKSPACE>` | Workspace to store the traces in. |
