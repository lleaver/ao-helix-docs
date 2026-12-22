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
| `nemo agent` | Agent lifecycle management. |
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
*Commands for setting up NeMo Helix.*

### nemo agents
### nemo insights
### nemo intake