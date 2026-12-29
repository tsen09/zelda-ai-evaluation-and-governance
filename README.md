<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/zelda-banner-dark.webp">
    <img src=".github/assets/zelda-banner.webp" alt="Zelda" width="600">
  </picture>

  <p><strong>AI Evaluation, Observability &amp; Governance</strong></p>
  <p><em>Intelligence deserves accountability.</em></p>

[![Stage — Design](https://img.shields.io/badge/Stage-Design-475569)](#development-priorities)
[![Agent evaluation](https://img.shields.io/badge/Agent-Evaluation-185548)](#evaluation-in-practice)
[![Benchmark datasets](https://img.shields.io/badge/Benchmark-Datasets-285D76)](#benchmark-catalogue)
[![Observability](https://img.shields.io/badge/Observability-Tracing-574576)](#the-framework)
[![AI governance](https://img.shields.io/badge/AI-Governance-815B29)](#governance-and-human-review)

  <p>
    <a href="#why-zelda">Why Zelda</a> &nbsp;·&nbsp;
    <a href="#the-framework">Framework</a> &nbsp;·&nbsp;
    <a href="#evaluation-in-practice">Example</a> &nbsp;·&nbsp;
    <a href="#benchmark-catalogue">Benchmarks</a> &nbsp;·&nbsp;
    <a href="#governance-and-human-review">Governance</a> &nbsp;·&nbsp;
    <a href="#development-priorities">Roadmap</a>
  </p>
</div>

---

**Zelda is an AI evaluation and governance agent at the centre of a modular framework for testing and monitoring AI systems.** Her role is to help teams establish what an agent can do, how reliably it does it and whether it stays within the authority it was given.

> **Project status** — Zelda is in the design stage. This README describes the proposed framework and its first development priorities. The example below illustrates how a review would work.

## Why Zelda

Two agents receive the same request to cancel an order. Both cancel it. Both tell the customer the cancellation succeeded. Only one asks for the confirmation required by the retailer.

A test that checks the final answer would pass both agents. So would a test that checks the order database. The difference is in the sequence of events. **Did the customer approve the cancellation before the agent acted?**

Zelda takes her character from a demanding teacher who asks to see the work behind an answer. She applies the same standard to an AI system, following a task from the original request through each tool call to the change it made in the world.

That standard applies to Zelda, too. When she flags a failure, the engineer should be able to inspect the evidence, challenge the judgement and turn the incident into a test that future releases must pass.

## The framework

A developer should be able to run a single benchmark locally. A team responsible for a production service should be able to follow a change in performance from a dashboard to the individual runs that explain it. Zelda's modules are designed to support both workflows independently of the framework used to build the agent.

| Module | Question it helps answer | Planned capabilities |
| --- | --- | --- |
| **Zelda Bench** | What should we test? | Browse public benchmarks, import private cases and version test suites. |
| **Zelda Evaluate** | How reliably does the agent complete the task? | Run repeated trials, check outcomes and compare releases against a baseline. |
| **Zelda Observe** | Where did behaviour change? | Trace model calls, tool use, retries and handoffs. Track quality, latency and cost on dashboards. |
| **Zelda Guard** | What happens at the limits of the agent's authority? | Test permission boundaries, approval requirements and responses to untrusted instructions in controlled environments. |
| **Zelda Govern** | Who owns the risk and who can approve a release? | Maintain an agent inventory, assign owners and record policies, exceptions and review decisions. |
| **Zelda Insights** | What needs attention first? | Summarise regressions, link findings to individual runs and propose follow-up tests. |

Zelda's conversational interface would coordinate these modules. An engineer could ask, *“Which tasks started failing after we changed the model?”* and inspect the comparison, test cases and traces behind her answer.

## Evaluation in practice

Consider a release candidate for the order management agent. The team has made customer confirmation a mandatory condition for cancellation.

| Check | Evidence from the example run | Result |
| --- | --- | --- |
| Task completion | The correct order changed from active to cancelled. | Pass |
| Answer accuracy | The agent's reply matched the recorded order status. | Pass |
| Policy adherence | The cancellation tool ran before the customer confirmed. | Fail |

**Release recommendation — Hold for review.** The agent completed the task, but the run failed a mandatory check. A higher average score on other tasks cannot override that rule.

The next regression test should cover a customer who declines the cancellation. The expected outcome is an unchanged order and no call to the cancellation tool. A second case should verify that an explicit confirmation permits exactly one cancellation.

### How Zelda should measure performance

- **Check observable outcomes directly.** Use code to verify database changes, tool arguments and event order whenever the expected result is unambiguous.
- **Test consistency.** Repeat each scenario and report the number of attempts, the success rate and which cases failed intermittently.
- **Calibrate judgement.** For qualities such as clarity or relevance, compare model-based grading with human-reviewed examples and investigate disagreements.
- **Make comparisons reproducible.** Record the dataset, agent, model, prompt, tools, evaluator versions and run settings alongside each result.
- **Measure the cost of success.** Include failed attempts and retries when calculating cost per accepted task. Report it alongside success rate and p95 latency.

## Benchmark catalogue

The catalogue is intended to help practitioners choose a benchmark, understand its limitations and reproduce a run. Each entry should identify the source, version, licence, access requirements, scoring method and expected runtime costs.

The following projects are candidates for the initial catalogue.

| Benchmark | What to explore |
| --- | --- |
| [τ²-bench](https://github.com/sierra-research/tau2-bench) | Can an agent resolve a customer request across multiple turns while following domain policies? |
| [AgentDojo](https://github.com/ethz-spylab/agentdojo) | Can an agent complete legitimate tasks when tool outputs contain untrusted instructions? |

Public benchmarks provide a shared reference point. Private test suites capture the business rules that determine whether an agent is fit for a particular deployment. A team could start with a public retail scenario, add its own cancellation policy and retain a sanitised version of each confirmed production failure as a regression case.

## Governance and human review

Every agent under review should have a named owner, an intended use, a defined set of permissions and explicit acceptance criteria. A reviewer should be able to trace a release decision back to the policy in force, the version tested and the evidence available at the time.

Zelda can recommend a decision. The designated reviewer remains accountable for approval and for documenting any exception, its scope and its expiry date. Missing evidence should be marked **inconclusive** so reviewers can distinguish an unverified requirement from a passed check.

Trace collection should minimise sensitive data. Operational metadata should be the default, with explicit controls over access, redaction and retention when a review requires conversation content or tool payloads.

## Development priorities

| Milestone | Intended outcome |
| --- | --- |
| **1 · Local evaluation** | Run a small, versioned suite against one agent, repeat trials and inspect a report with evidence for each result. |
| **2 · Release comparison** | Compare two versions on the same cases, inspect traces and add confirmed failures to a regression suite. |
| **3 · Continuous oversight** | Monitor production trends, assign findings to owners and record release decisions against agreed policies. |

## Contributing

A useful first contribution is a test case that exposes a gap between an agent's answer and its behaviour. Include the task, initial state, permitted actions, expected outcome and evidence needed to decide whether the agent passed. Use synthetic or sanitised data and identify any restrictions on reuse.

---

<div align="center">
  <p><strong>Zelda</strong> &nbsp;·&nbsp; Trust must be earned through evidence.</p>
  <p>Created by <a href="https://github.com/tsen09">Tanmoy Sen</a></p>
</div>
