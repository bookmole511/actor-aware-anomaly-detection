# Actor-Aware Anomaly Detection

[한국어 개요](README.ko.md) · [Experiment plan (KO)](docs/evaluation.md) · [MIT license](LICENSE)

Explainable behavioral anomaly detection for human-AI environments with evidence-aware actor attribution and baseline contamination mitigation.

**When a human, an AI agent and a scheduled job share one account, whose behavior should define “normal”?**

> **Status — research design.** This repository contains the proposed architecture and evaluation protocol. There is no runnable detector, dataset or benchmark result yet.

## A shared account, three different routines

Imagine a person performing 100 actions a day and a scheduled job performing another 100. An AI agent begins performing 800 routine actions under the same account. Later, the person performs an unusual burst of activity. Would a detector trained on the combined history still notice?

The study will replay the same held-out events against a pooled baseline and a baseline separated by verified actor type. Separation may help, but sparse histories or attribution errors could erase that gain. We will report both outcomes.

## Research questions

| Question | What we will measure |
|---|---|
| Can we distinguish human, AI and automated execution when evidence is incomplete? | Classification errors and coverage on mixed sessions and unseen tools |
| Does routine AI activity change detection for humans? | Misses and false alerts as the AI share varies, controlling for sample size |
| When does separating baselines help? | Human anomaly recall at a fixed validation false-alert budget, abstentions and resource cost |

## Proposed analysis path

```mermaid
flowchart LR
    E[Observed events] --> Q[Check data quality]
    Q --> A[Assess actor evidence]
    A --> B[Select baseline]
    B --> D[Score and explain]
    D --> R[Compare predictions]
    T[Held-out labels] --> R
```

- **Distinguish execution from authorship.** A person can run an AI suggestion manually. An account or a command string alone cannot establish who controlled execution.
- **Preserve uncertainty.** Unverified events can still be assessed against common patterns. They cannot update a verified actor's profile.
- **Test for leakage.** Only the evaluator can join predictions with held-out labels. The initial simulator will emit synthetic observations without executing commands.
- **Keep the first experiment small.** Compare pooled and evidence-aware profiles on a CPU before adding embeddings or a dashboard. The planned workflow requires no external LLM or private repository.

## Design notes

Detailed notes are currently in Korean.

| Document | Focus |
|---|---|
| [Scope and threat model](docs/scope.md) | Shared accounts, mixed control and limits of attribution |
| [Architecture](docs/architecture.md) | Example event, evidence levels, scoring and controlled updates |
| [Evaluation](docs/evaluation.md) | Time splits, five comparison groups, missing data and falsification criteria |
| [Roadmap](docs/roadmap.md) | First demonstration and completion criteria |
| [Related work](docs/related-work.md) | Public references and questions for comparison |
