# Set Up NeMo Helix

This page provides instructions for setting up NeMo Helix. You'll first install nemo-platform, either using PyPI or from source. Then, you'll start the services, and verify your setup.

Before setting up NeMo Helix, check that your system meets the following specifications.

## Prerequisites

* macOS or Linux
* Python 3.12 or 3.13
* 16 GB available disk space and 8 GB RAM
* Docker installed and running for local services
* An API key for a supported model provider such as NVIDIA Build, OpenAI, Anthropic, or Google Gemini. You can also use a running local Ollama instance without an API key.


## Install with PyPi

The simplest way to install NeMo Helix is through PyPI, using the pip tool.
In your terminal, run the following command: 

```bash
pip install "nemo-platform[all]"
```

Optionally, for a faster install, create a local python environment and then use the uv tool:

```bash
uv venv
source .venv/bin/activate
uv pip install "nemo-platform[all]"
```

## Install with source

If you plan to contribute to NeMo Helix, or modify its source code, use the source checkout instead. 

This installation method requires additional packages: 
* [Git](https://git-scm.com/)
* GNU Make
* a C compiler
* [Flox](https://flox.dev/docs/install-flox/install)

Check that these packages are available. Once your environment is prepared, run the following commands:

```bash
git clone https://github.com/NVIDIA-NeMo/nemo-platform.git
cd nemo-platform
make bootstrap
flox -q activate
```

## Start and Verify your Setup

After installing with either installation method, run the setup wizard.

```bash
nemo setup
```

This will take you through a series of interactive prompts. Choose to start services locally, then follow the prompts to connect your model provider and model. NeMo Helix uses your connected model for services that require inference (for example, Experimentalist). 

The wizard also offers to install skills for your coding agent, and deploy a demo agent (a simple calculator agent). Neither of these options are required.

Once you've completed setup, check the status of your services:

```bash
nemo services status
```

If your services are installed and running, you should see Health: healthy.

```bash
Scope:    1bd25707-8080
PID:      881052
Mode:     background
Address:  127.0.0.1:8080
Uptime:   25h32m20s
Health:   healthy
Log:      /home/user/.local/state/nmp/instances/[1bd25707-8080]/services.log
```

## Next Steps
* Navigate to the [Architecture](Architecture.md) page to understand NeMo Helix's architecture.
* Navigate to the [Home](../Home.md) page to try out common workflows.