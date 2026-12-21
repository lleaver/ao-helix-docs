# Using the NeMo Helix CLI

The NeMo Helix command line interface (CLI) uses the following format: 
`nemo [GLOBAL OPTIONS] COMMAND [ARGS]...`

For example, to list workspaces in JSON format, run:
```bash
nemo --output-format json workspaces list
```

Add `--help` after a command or subcommand to see its options. `nemo --help` displays all available commands. 

## Available Global Options:
  --base-url <BASE_URL>
      Base URL for the NeMo Platform API
  --output-format, --output, -f <OUTPUT_FORMAT>
      Specify an output format for how results are printed. 
      [possible values: table, json, yaml, markdown, csv, raw,
      code]
  --no-truncate
      Don't truncate long values in table/markdown/csv output
  --timestamp-format <TIMESTAMP_FORMAT>
      Specify a timestamp format for table/markdown/csv output 
      [possible values: relative, iso8601]
  --verbose, -v
      Enable verbose messaging. This only impacts logs that are visible, it doesn't change any data outputs.
  --agent-mode, -A
      Enable agent-friendly output mode with extra context for coding agents.
  --no-telemetry
      Disable anonymous usage telemetry for this invocation.


## Available Top-Level Commands
Setup:
  nemo setup             Set up NeMo Platform: connect or start services, configure a provider, install skills.
  nemo auth              Manage authentication for NeMo Platform.
  nemo services          Run platform services locally.
  nemo skills            Install AI agent skill files for Nemo.

Organization:
  nemo files             Manage files.
  nemo inference         Inference operations.
  nemo jobs              Manage jobs.
  nemo models            Manage models.
  nemo secrets           Manage secrets.
  nemo workspaces        Manage workspaces.

Functions:
  nemo chat              Start an interactive chat session with a model.
  nemo docs              Read NeMo Platform documentation.
  nemo wait              Wait for resources to reach a desired status.
  nemo agent             Commands for AI agent context and capability discovery.
  nemo plugins           Commands for plugin discovery.
  nemo agents            Plugin commands for agents.
  nemo data-designer     Plugin commands for data-designer.
  nemo guardrail         Manage guardrails.
  nemo auditor           Plugin commands for auditor.
  nemo anonymizer        Plugin commands for anonymizer.
  nemo evaluator         Plugin commands for evaluator.
  nemo customization     Plugin commands for customization.
  nemo insights          Plugin commands for insights.
  nemo safe-synthesizer  Plugin commands for safe-synthesizer.
  nemo experiments       Manage experiments.
  nemo intake            Intake operations.

## Full Reference (for Agent Optimization)

### nemo setup
### nemo services
### nemo files
### nemo inference
### nemo jobs
### nemo models
### nemo secrets
### nemo workspaces
### nemo chat
### nemo docs
### nemo wait
### nemo agents
### nemo insights
### nemo intake