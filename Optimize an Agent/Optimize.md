# Run the Optimization Loop with Experimentalist

The Experimentalist runs an evaluation and optimization loop that evaluates and makes changes to your open-source agent harness to improve its performance.

The Experimentalist has two modes.
- Insight-driven: You generate Insights with the [Analyst](../Optimize%20and%20Agent/Analyze-Traces.md). The Experimentalist takes an Insight of your choice as input, along with your agent's source code. It uses the eval-author tool to generate an evaluation dataset based on the chosen Insight. Then, it runs the optimization loop.
- Dataset-driven: You create your own evaluation dataset. The Experimentalist takes an Insight as input, along with your agent's source code. Then, it runs the optimization loop.



## Prerequisites

agent: <name>
  task_template: ./path/to/task_template
  datasets:
    train: ./path
    validation: ./path

## Running the Experimentalist

Before running a job, use the following command to check that all components are accessible. 

```bash
nemo agents experimentalist doctor
```

The `doctor` command checks that you have configured a default and fast model, that NeMo Helix is reachable, and that you have created an optimizer.yaml.

```bash
nemo agents experimentalist run
```