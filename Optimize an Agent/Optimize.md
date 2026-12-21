# Run the Optimization Loop with Experimentalist

The Experimentalist runs an evaluation and optimization loop that evaluates and makes changes to your agent harness' source code to improve your agent's performance.

The Experimentalist has two modes.
- **Insight-driven:** You generate Insights with the [Analyst](../Optimize%20an%20Agent/Analyze-Traces.md). The Experimentalist takes an Insight of your choice as input, along with your agent's source code. It uses the eval-author tool to generate a set of Harbor tasks for evaluation based on the chosen Insight. Then, it runs the optimization loop.
- **Dataset-driven:** You create your own evaluation set of Harbor tasks. The Experimentalist runs the optimization loop using your dataset.

```text
        INSIGHT-DRIVEN                      DATASET-DRIVEN

            Insight                       Your Harbor tasks
               │                                  │
               ▼                                  │
          Eval Author                             │
               │                                  │
               ▼                                  │
       Generated Harbor tasks                     │
               │                                  │
               └────────────────┬─────────────────┘
                                │
                                ▼
                       Optimization loop ◀─────── Original agent source code
                      ┌─────────────────────┐
                      │ Evaluate baseline   │
                      │         │           │
                      │         ▼           │
                      │ Propose changes     │
                      │         │           │
                      │         ▼           │
                      │ Implement changes   │
                      │         │           │
                      │         ▼           │
                      │ Evaluate candidates │
                      │         │           │
                      │    Repeat as needed │
                      └─────────┬───────────┘
                                │
                                ▼
                      Improved agent source code
                      (and evaluation results)
```

## Prerequisites

The Experimentalist requires an `optimizer.yaml` specification file to configure your job in the directory where you'll run the Experimentalist. If you previously ran the Analyst, you can reuse the `optimizer.yaml` file you created for that run if you add the additional required fields.

The minimal `optimizer.yaml` required to run the Experimentalist looks like:

```yaml
agent: <agent name>
agent_source: ./path/to/agent
task_template: ./path/to/task_template
datasets:
  train: ./path/to/training_split
  validation: ./path/to/validation_split
```

Let's take a look at each of these elements in more detail.

1. `agent` is the name you want to use to identify your agent. In Insight-driven mode, the agent name must match the agent name in the selected Insight.

2. `agent_source` is the path to a directory, or a URL to a Git repository, containing your agent's source code. 

> [!TIP]
> If `agent_source` is a Git repository URL, the Experimentalist creates a draft pull request with the improved agent code by default.

In addition to your agent's source code, this directory must also contain a `harbor_wrapper.py` file, which is the adapter that tells Harbor how to run your agent during an evaluation. `harbor_wrapper.py` must define an agent class that wraps Harbor's BaseAgent, and defines four functions: `name()`, `version()`, `setup()`, and `run()`.

The following is a basic example of the structure of this file:

```python
from harbor.agents.base import BaseAgent
from harbor.environments.base import BaseEnvironment
from harbor.models.agent.context import AgentContext


class WrappedAgent(BaseAgent):
    @staticmethod
    def name() -> str:
        # Returns agent name
        return "agent-name"

    def version(self):
        # Returns version number (can be none)
        return None

    async def setup(self, environment: BaseEnvironment):
        # Uploads agent source code to the environment
        await environment.upload_file("agent.py", "agent.py")

    async def run(self, instruction, environment: BaseEnvironment, context: AgentContext,) -> None:
        result = await environment.exec(
            f"python agent.py --prompt {instruction} > answer.txt"
        )
```

For a complete `harbor_wrapper.py` example, see [Harbor Wrapper](Harbor-Wrapper-Example.txt).

For additional information, consult the [Harbor documentation](https://docs.harborframework.com/agents/custom-agents#external-agent).

3. `task_template` is the path to a directory containing a Harbor task template. [Harbor](https://www.harborframework.com/) is a framework for agent evaluations. It requires tasks to be organized in a particular format. With Insight-driven optimization, the eval-author tool uses the template to generate an evaluation dataset with tasks in the correct Harbor format. Dataset-drive optimization also requires it to be present.

The structure of a Harbor task looks like:

```text
task-template/
├── instruction.md         # Task instructions
├── task.toml              # Configuration and metadata
├── environment/
│   └── Dockerfile         # Container definition
├── solution/
│   └── solve.sh           # Solution script
└── tests/
    ├── test_outputs.py    # Pytest unit tests
    └── test.sh            # Test verification script
```

Harbor is installed as part of NeMo Helix's `nemo-platform[all]` installation. Use the following Harbor CLI command to generate an empty task:

```bash
harbor task init task-template
```

This command will prompt you to choose a value for "Organization." This value becomes the first part of the task name, <organization>/task-template. Any organization name works. 

If the task template is successfully created, you'll see an output like the following:

```bash
Organization: none
✓ Task initialized in task-template
Next steps:
- Add your instruction to: task-template/instruction.md
- Define the environment by implementing the Dockerfile: task-template/environment/Dockerfile
- Use the test script to generate a reward: task-template/tests/test.sh
- Fill out the solution: task-template/solution/solve.sh
```

4. `datasets.train` and `datasets.validation` are paths to the training and validation splits of your evaluation dataset. These should both be directories.

For Insight-driven optimization, each directory can be left empty. The eval-author tool will automatically create Harbor tasks. Optionally, you can also write your own Harbor tasks inside each directory. In this case, eval-author will use your chosen Insight to add additional metrics to the task's verifiers.

For dataset-driven optimization, create a complete evaluation dataset, split into training and validation. For detailed instructions about creating Harbor tasks, see the [Harbor Documentation](https://docs.harborframework.com/tutorials/create-a-task).

## Running the Experimentalist

Before running a job, run the `doctor` command to check that all items required for the run are present and accessible. 

```bash
nemo agents experimentalist doctor
```

If there is a file at `.nemo-optimizer/insights.yaml`, or the command is run with an `--insight <insight-id>` flag, the `doctor` command runs in Insight-driven mode, and allows your training and validation directories to be empty. To run `doctor` in dataset-driven mode, which checks that your training and validation directories include Harbor tasks, run the command without the `--insight` flag, and make sure there is no `.nemo-optimizer/insights.yaml` file.

For **Insight-driven optimization**, run:

```bash
nemo agents experimentalist run --insight <insight-id>
```

where <insight-id> is the id of the Insight you want to use.

For **dataset-driven optimization**, run:

```bash
nemo agents experimentalist run --no-insight
```

> [!TIP]
> Experimentalist runs can take multiple hours to complete. Try running Experimentalist in a tmux session to avoid interrupting runs. 

## Using Experimentalist Output

The results of a run are written to `.nemo-optimizer/experiments/<timestamp>-<id>/`. Under this directory, the `eval-and-optimize/` directory contains outputs from the run. 

The run directory has the following structure:

```text
.nemo-optimizer/experiments/<timestamp>-<id>/
├── <winning agent files>          # Copy of the improved agent's code
└── eval-and-optimize/
    ├── OPTIMIZATION.md            # Final report: start here
    ├── run.json                   # Run state, including the winning agent
    ├── source-agent/              # Copy of your original agent code
    ├── agents/
    │   ├── agent-0/               # Agent code with no modifications (baseline)
    │   ├── agent-1/               # Agent code with suggested modification
    │   └── ...
    ├── candidates/
    │   └── <candidate-id>.json    # Metadata and scores for each candidate
    ├── analysis/
    │   ├── round-0.md             # Failure analysis for each round
    │   ├── round-0-goal.json      # Goal tree used for trajectory scoring
    │   └── ...
    ├── results/
    │   └── <agent>-<split>/       # Harbor evaluation output per candidate and split
    └── eval_author/               # Generated Harbor tasks (created in insight-driven mode)
```

Start with `eval-and-optimize/OPTIMIZATION.md` which contains a summary of the Experimentalist run and information about the improved agent. 
