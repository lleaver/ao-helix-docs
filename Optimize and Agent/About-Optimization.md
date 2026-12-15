# Optimize an Agent

Agent Optimization is used to analyze an agent's behavior, recommend fixes, and then apply those fixes. NeMo Helix's agent optimization workflow can be used with any existing agent if you have access to that agent's source code and traces. 

The agent optimization workflow has two major components:
1. Analyze agent traces to identify failure patterns (Analyst agent)
2. Run the agent optimization loop to address failure patterns (Experimentalist agent)

```text
       ANALYZE                        EXPERIMENT

   Intake                   
     │                         ┌─────────────────────────────────┐
     ▼                         │                                 │
  Analyst ───▶ Insight ───────▶│ Eval Author ───▶ Eval suite     │
                               │                      │          │
                               │                      ▼          │
                               │ Agent source ───▶ Optimizer     │
                               │                      │          │
                               └──────────────────────┼──────────┘
                                                      ▼
                                            Improved agent source
```

## Get Started with Agent Optimization

To run agent optimization, first set up observability with NeMo Intake. Instructions for setting up NeMo Intake are in [Observability with NeMo Intake](../Set%20Up%20Agents/Observability.md)


Once you've set up observability, [analyze your agent's traces with the Analyst agent to extract Insights.](Analyze-Traces.md)

After extracting Insights, [run the optimization loop with the Experimentalist agent](Optimize.md) to address one of the identified failure patterns with code changes.
