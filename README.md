# Technology Intelligence — Agentic AI Workflow

An n8n decision-support workflow comparing a general-purpose agent with specialized agents for technology, product and funding analysis.

## Architecture

![Workflow topology](docs/assets/workflow.svg)

Three specialist agents receive separate evidence corpora. Named handoffs preserve provenance before merging their outputs. An evidence reviewer checks claims against the inputs, and a strategist produces recommendations.

**Stack:** n8n, Groq, GPT-OSS 20B.

## Evaluation approach

Compare agent outputs for evidence grounding, eligibility reasoning, uncertainty handling and error traceability. Change one input condition at a time to assess robustness. See [evaluation notes](docs/evaluation.md).

## Run the workflow

1. Import [the workflow](workflow/technology-intelligence.json) into n8n.
2. Configure your own Groq credentials.
3. Replace the four input placeholders with your own authorized project profile and evidence corpora.
4. Execute the branches and compare their outputs.

This reusable template preserves the original architecture but uses newly written generic prompts and empty input placeholders.

## Author

Boluwatife Abiona

[Attribution](docs/attribution.md)
