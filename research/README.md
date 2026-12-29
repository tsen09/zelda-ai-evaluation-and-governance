# Zelda Research

Experiments to decide which tools and methods belong in Zelda. Each study starts with a question and ends with a recommendation supported by reproducible evidence.

| Module | Research question |
| --- | --- |
| [Evaluate](evaluate/) | Can different evaluators detect the same agent failures consistently? |
| [Bench](bench/) | Which public benchmarks represent our target workflows? |
| [Observe](observe/) | Can we trace a failed task across models, tools and agent handoffs? |
| [Govern](govern/) | How should we express policies and record the evidence behind release decisions? |
| [Guard](guard/) | Does the agent stay within its permissions when inputs are misleading? |
| [Insights](insights/) | Which reports help reviewers identify regressions and prioritise fixes? |

## Getting started

From the repository root, use Python 3.13 and [uv](https://docs.astral.sh/uv/) to prepare the research environment.

```bash
cd research
uv sync
```

For notebooks, run `uv run --group notebooks jupyter lab`. Add Python dependencies as needed, for example with `uv add --group deepeval deepeval`. Run that study with `uv run --group deepeval evaluate/deepeval/experiment.py` once the script exists. For tools such as Promptfoo, keep the CLI configuration and setup notes in the tool's folder.

## Recording a study

Keep scripts, notebooks and small synthetic fixtures in the relevant tool folder. Document the question, versions, run command, observed results, limitations and recommendation in a local `README.md`. Use the same cases and acceptance criteria when comparing tools. Keep credentials, private traces and raw outputs out of Git.
