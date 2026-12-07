# AI Model Routing Strategy

## Purpose

This document defines how to choose a model, and how much reasoning to spend, for AI-assisted software engineering work. It names no model. Models change every few months, while the criteria for choosing one stay stable. Map each tier to whatever your provider offers today and revisit that mapping often.

Goals: engineering quality, cost efficiency, context efficiency and a sustainable provider budget.

> Use the cheapest model, at the lowest effort, that finishes the task. Judge cost per finished task, not per token.

---

# What the Research Says

| Finding | Source | How it applies here |
|---|---|---|
| Route by role, with a reasoning budget, and let a role fall back to the parent session's model | pstack (model configuration per role) | Roles and tiers below; no model is pinned in the repo |
| The strongest tier runs only when named, or after two runs of the same brief fail at the lower tier. No role runs above an effort ceiling | pstack | Escalate on evidence, never on a feeling that a task is important |
| Review uses independent verifiers, and the agent that wrote the change never approves it. Verifier count is a cost dial, and a full panel is token intensive | pstack, and Lauren Tan's interview with Matt Pocock | One independent review by default; a larger panel only for high assurance |
| Review runs in a fresh context so the implementer's reasoning does not leak. Delegated workers talk through context pointers, not copied text | Matt Pocock's skills (`code-review`, `implement-spec`) | Fresh context is the minimum independence; sparse handoffs |
| Parallel implementers trade reading each change for throughput. Recursive subagents can multiply tokens | Matt Pocock's skills and issue tracker | Fan out only when tasks are independent and the cost is justified |
| Change the effort level before changing the model. Put search and test runs on a cheaper tier. Skip the split for one chain of dependent steps or work that fits one context window | Anthropic's model guide, as reported by Flavio Copes | Two dials, and a default of one model per task |
| Splitting two real tasks across models cost 16% to 40% more than one model doing the whole task. A split paid off on a very large read-heavy search. A small task finished on the cheapest tier for a fraction of the cost | Flavio Copes, "Splitting a coding task across models cost me more than using one" | Choose the model per task, not per step, and split only with evidence |
| Skills shrink as models improve, keeping workflow and judgment and dropping command detail | Lauren Tan | Re-evaluate the tier mapping and prune instructions as models change |

Sources are listed at the end.

---

# Two Dials: Tier and Effort

Every choice has two independent dials.

- **Tier** is the capability class of the model: Fast, Balanced, Deep or Expert.
- **Effort** is how much reasoning that model spends on the task.

Turn effort up before moving to a stronger tier. A stronger tier at low effort is often cheaper than a weaker one at maximum effort, so when a task needs more, test the next tier at a lower effort before you pay for the top of the one you are on. Cap effort for every role. Nothing needs to run at the absolute maximum by default.

A reasoning budget is a single setting that lowers the target effort of every role at once: large keeps defaults, medium lowers one step, small lowers two. Use it to trade quality for cost across the board.

---

# Roles, Not Models

Name the job, then give each job a tier and an effort. The repository never pins a model: no agent frontmatter, provider template or skill names one. A role resolves to a model in your own local configuration, or to the parent session's model when nothing is set. That fallback is the default and is usually right.

| Role | Does | Typical tier and effort |
|---|---|---|
| Implementation | Writes and changes code | Balanced, medium or high |
| Investigation | Searches, explains, traces | Fast or Balanced, low or medium |
| Judgment and prose | Design calls, plans, writing | Balanced or Deep, high |
| Review | Independent check of the change | Balanced fresh context, or Expert for high assurance |

The hidden tier agents (`general-fast`, `general-complex`) differ only in their instructions. They are meant to run on a model of the matching tier, which stays your decision.

---

# One Model Per Task

Start with one model for the whole task. Splitting a task across models adds briefing, repeated file reads and a handoff, and in measured runs it cost more than it saved. Reasons it can still pay:

- the task has a very large amount of material to read, most of it irrelevant to the decision;
- the output of a step is long and only a few lines matter (a test log, a search result);
- the step has an objective check, so a cheap worker's mistake is easy to catch.

When you do split, the stronger model keeps the decisions and the volume goes to the cheaper tier:

| Work | Tier | Why |
|---|---|---|
| Planning, design calls, final review | Stronger | A bad plan makes every later step wrong |
| Searching the codebase | Cheaper | Many tokens read, and a wrong result is easy to spot |
| Running tests and reading logs | Cheaper | Long output, few relevant lines |
| Code edits | Stronger, until a build or test can catch a bad edit | A cheap mistake here is expensive to find |

Make the handoff small and checkable. Ask a worker for things the lead can verify in seconds (file paths, a diff, a test log) and tell it not to make design decisions. A prose summary cannot be checked without redoing the work. Pass context by pointer to a spec, a ticket or a file, not by copying it.

Do not split a single chain of dependent steps, or work that fits in one context window.

---

# Tiers

Tiers describe a capability class and its cost, not a product.

## Fast

Small, cheap and quick. For high-volume, low-risk work: documentation, commit messages, explanations, formatting, mechanical transformations, small configuration changes, simple scripts. Do not use it for architecture, security-sensitive code, financial logic, concurrency, critical migrations or hard debugging.

## Balanced (the default)

Enough reasoning for most daily work at a sustainable cost: features, bug fixes, tests, debugging, reviews, moderate refactors. Most tasks stay here. When in doubt, start here.

## Deep

Better repository-wide understanding. For large refactors, multi-module changes, unfamiliar codebases, architectural and framework migrations, and changes spanning several domains.

## Expert

The strongest and most expensive tier. It validates important decisions and is an escalation target. It is not an implementation default. For architecture and design review, security analysis, correctness verification, concurrency and distributed systems review, and critical business logic.

---

# Task Routing Matrix

| Task type | Tier | Review |
|---|---|---|
| Documentation, commit messages | Fast | none |
| Small bug fix | Balanced | gates |
| Regular feature | Balanced | one independent review |
| Medium refactor | Balanced | one independent review |
| Large refactor | Deep | one independent review |
| Architecture change | Deep | Expert review |
| Security-sensitive change | Deep | Expert review |
| Distributed systems, concurrency-heavy code | Deep | Expert review |
| Data pipeline, infrastructure | Balanced or Deep, by complexity and risk | by risk |
| Critical business logic | Deep | Expert review |

---

# Orchestration Modes

## Lean

Maximum cost efficiency, for documentation, simple fixes, configuration and isolated changes. A Fast or Balanced tier implements and deterministic gates validate. No reviewer.

```mermaid
flowchart TD
    model[Fast or Balanced] --> impl[Implementation]
    impl --> gates[Deterministic gates]
```

## Standard

Balance quality and cost. Balanced tier by default, escalate only when required, no duplicate agents with overlapping context.

```mermaid
flowchart TD
    bal[Balanced] --> research[Research and planning]
    research --> impl[Implementation]
    impl --> gates[Deterministic gates]
    gates --> review[One independent review]
```

## High assurance

For high-impact changes: financial impact, authentication and authorization, security boundaries, data integrity, distributed consistency, irreversible migrations, external contracts, compliance and critical infrastructure.

```mermaid
flowchart TD
    deep[Deep] --> impl[Implementation]
    impl --> gates[Deterministic gates]
    gates --> expert[Expert review, different model]
    expert --> verdict[Independent verdict]
```

Keep the gates, require deeper validation, and let a different model review. A larger panel of reviewers is a deliberate spend, and each added reviewer needs a reason.

---

# Escalation

Always start at the lowest capable tier and effort.

```mermaid
flowchart TD
    bal[Balanced] -->|evidence of difficulty| deep[Deep]
    deep -->|critical decision| expert[Expert review]
```

Escalate on evidence:

- two runs of the same brief failed at the current tier;
- the root cause is still unclear after investigation;
- the architectural impact grew or several domains are involved;
- the correctness risk is high.

Raise effort first. Move up a tier only after that fails.

---

# Review

The agent that implemented a change never approves it. Independence has levels, and each costs more:

1. **Fresh context.** A new session or a generic subagent that sees the diff and the acceptance criteria but not the author's reasoning. This is the default. A fork of the author's context does not count.
2. **Different model.** Add it when the risk justifies the cost. Different models surface different problems, which a single model playing several personas does not.
3. **A panel.** Several independent reviewers, with a lead that removes duplicates and sorts findings into act on, consider, noted and dismissed. Keep the dismissed list visible so a bad filter can be overruled.

Run the deterministic gates before any model review. A failing command costs nothing and is more reliable than a model verdict.

---

# Cost Guidelines

- **Let commands decide first.** Format, vet, lint, tests and style checks come before model tokens.
- **Guard the context window.** Send bulk reading to a worker and keep summaries, not raw payloads, in the main thread. Reduce repeated repository exploration, duplicate prompts and repeated skill loading. Prefer short handoffs and reusable artifacts.
- **Keep always-loaded text small.** Skill descriptions and instruction files cost tokens on every turn. A description earns its place only if it changes behavior.
- **Reserve the strongest tiers** for uncertainty, high risk, architectural decisions and independent validation. Using them on simple tasks reduces capacity without improving outcomes.
- **Be careful with parallelism and recursion.** Parallel and recursive subagents multiply context loading and token use. Run in parallel only when tasks are independent, contexts do not overlap and the benefit is clear. Recursive subagents are a known cost risk: an open issue on the skills repository reports a research run where a background agent spawned more agents.

---

# Measure

Compare setups per finished task. Take a task with a clear end (tests pass, build is green), run it both ways, and record what each run cost and whether it finished. Keep a split or a stronger tier only if it finishes the same tasks for less.

The `evals/` harness of the companion skills repository does this for the Go skills: it runs the same scenarios with and without skills and grades the results with commands, recording quality, time and tokens.

Revisit this mapping whenever a new model generation arrives, and prune instructions the newer models no longer need.

---

# Where Models Are Chosen

In a session, when you start it or dispatch an agent, or in your own local configuration. Never in this repository. The largest efficiency gains come from fewer unnecessary dispatches, no duplicated context, choosing the tier by risk and complexity, and reserving expert tiers for expert tasks.

---

# Sources

- pstack, model configuration per role and reasoning budget: https://github.com/cursor/plugins/tree/main/pstack
- Lauren Tan with Matt Pocock, on shipping at scale with agents: https://www.youtube.com/watch?v=MN9dGgmLyso
- Matt Pocock's skills, `code-review` and `implement-spec`: https://github.com/mattpocock/skills
- Flavio Copes, "Splitting a coding task across models cost me more than using one": https://flaviocopes.com/one-model-for-everything/
