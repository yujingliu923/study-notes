# Stanford CS329Z, Lecture 12: How to Evaluate AI Agents: Benchmark Design

*Personal notes. [中文版](lecture-12-benchmark-design.zh.md)*

## What is a benchmark

- Starting from the basics
  - Modeling: next-token prediction
  - Training objective: minimizing cross-entropy loss
- For such tasks, evaluation can be formulated generally as `response = LM(prompt)`
- Large task collections bundling many NL tasks emerged for comprehensive evals
- As LMs became more capable, subsequent evaluations posed more difficult tasks

| Question | Benchmark type | Examples |
|---|---|---|
| Can LMs do well on tests humans take (SAT, AMC 12, AIME, GRE, APhO, Bar)? | Examination | MMLU, MMLU-Pro, GPQA, Humanity's Last Exam |
| Can LMs answer open-ended questions and hold multi-turn conversations? | Chat | AlpacaEval, Chatbot Arena |
| Do LMs refuse malicious queries and respect user constraints? | Safety | HarmBench, AIR-Bench |
| Can LMs accomplish a task by interacting with a digital or real environment over many turns? | Agent | see below |

**Summary**

- We use benchmarks to measure whether we've improved the behavior or capabilities of an LM-based system
- A benchmark is generally a set of prompts (questions, instructions, requests) plus a metric
- Otherwise they come in all shapes and sizes: task types, expected responses, grading methods

## Why benchmarks matter

The concept is not unique to NLP or AI. Benchmarks are important artifacts:

1. **Measurement:** develop models, prompts and scaffolds against empirical experiments
2. **Direction:** unite a field around shared problems and reflect what it has decided to work on
3. **Communication:** a common language, so "+5 on X" means the same to everyone and results are comparable across papers

**The dark side: Goodhart's Law**

> Any observed statistical regularity will tend to collapse once pressure is placed upon it for control purposes.

When a measure becomes a target, it ceases to be a good measure.

## Agent benchmarks

An agent benchmark asks a system to accomplish a task by acting in an environment over many steps, then grades what it accomplished.

| | Exam / chat / safety | Agent |
|---|---|---|
| Input | A prompt | A task plus an environment to act in |
| Interaction | One response | Many turns of action ⇔ observation |
| Output | Text | A trajectory plus a changed environment |

```mermaid
flowchart TD
    T["Task<br>goal + deliverable"] --> A["Agent<br>LM + scaffold (tools, prompts, memory)"]
    A -- action --> E["Environment<br>repo, website, terminal, database, simulated user"]
    E -- observation --> A
    A -.-> R["Trajectory<br>actions + observations"]
    E --> F["Final state<br>edited repo, purchase, updated DB"]
    R -.-> V["Verifier<br>run tests / check state"]
    F --> V
    V --> S["Score"]
```

## Two major components

**1. Task formulation:** the task you want solved

- **Problem statement:** what the agent is asked to do and the expected deliverable
- **Environment:** where the agent works and the initial assets available
- **Verification:** how the output is scored
- A fixed scaffold is optional

**2. Evaluation protocol:** how an agent system is run on the task (not tied to the benchmark itself)

- How many attempts / rollouts per task?
- How does a rollout terminate: max turns, wall-clock time, compute budget, or the agent's own accord?
- LM configuration (reasoning effort, temperature)
- Is the harness fixed or bring-your-own? Which tools? Is internet allowed?
- How are runs aggregated? Which dimensions (cost, turns, tokens) are reported?

## Case studies

TextWorld, ALFWorld (embodied AI), WebShop, SWE-bench, WebArena, τ-bench, Terminal-Bench, OSWorld, CodeClash, BrowseComp

## How agents get scored

| | Static (vs. a fixed reference) | Relative (vs. other agents or humans) |
|---|---|---|
| **Binary** (pass / fail) | Answer match: BrowseComp<br>Unit tests: SWE-bench, Terminal-Bench<br>State checks: WebArena, OSWorld, τ-bench | Win / loss vs. opponents: CodeClash (aggregated into Elo) |
| **Continuous** (graded score) | Partial credit: WebShop (attribute match)<br>Points / outcome value: TextWorld (game score), Vending-Bench (net worth) | Normalized to a baseline: AIRS-bench (vs. human SOTA) |

## What makes a benchmark "good"

There are others worth considering, and there is a natural tension between them. Benchmarks are "living" software whose properties evolve with the models.

- **Challenging:** hard enough to point out behavioral or capability gaps
- **Natural:** tasks reflect what people want, not difficulty for its own sake
- **Discriminative:** surfaces fine-grained differences between LMs
- **Easy to run:** as few commands as possible (ideally one), so others can reproduce it
- **Easy to verify:** verification runs smoothly and the metric is useful. For "write a really good TV show":
  - LM-as-a-judge: score the script against a rubric
  - Live evaluation: release it and measure ratings, viewership, retention
  - Heuristics: proxies such as awards or critic scores
- **Interpretable:** you can understand what drives the score
- **Durable:** resists contamination, gaming and reward hacking, so the score stays meaningful

## Benchmark lifecycle

**Propose → Adapt → Saturate → Replace**

| Area | Progression |
|---|---|
| Exams | MMLU → MMLU-Pro → GPQA → HLE |
| Math | GSM8K → MATH → AIME → FrontierMath |
| Chat | MT-Bench → AlpacaEval (length-controlled) → Arena-Hard |
| Coding | SWE-bench Verified → Multilingual → Pro → DeepSWE |
| Computer use / Web | WebShop → WebArena → OSWorld → BrowseComp |
| Terminal | Terminal-Bench 1.0 → 2.1 → 4.0 |
| Tool use / Customer service | ToolEmu → τ-bench → τ²-bench |
