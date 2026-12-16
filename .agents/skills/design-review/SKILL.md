---
name: design-review
description: Review a proposed design, architecture, RFC, or implementation plan against all four Staff Engineer skills (identifying-leverage, technical-strategy, incremental-delivery, debugging-decisions). Use when evaluating a design or plan to surface over-engineering, highlight existing tools to reuse, and clarify where to spend engineering and token budgets.
---

# Design Review

Evaluate a proposed design, architecture, or implementation plan against the four core skills in this repository and produce a concise, decision-oriented assessment.

## Steps

1. **Gather Context**:
   * Read `docs/company_context.md` and `docs/operational_context.md` if present.
   * If either is missing, infer what you can from the repository (existing tools, dependencies, infra configs, `AGENTS.md`, READMEs) and note any assumptions—do not block the review on running an interview first.

2. **Audit What Already Exists**:
   * Before critiquing or proposing alternatives, inspect the codebase and existing stack to see what tools, libraries, or platform features the team already operates that could replace custom components in the proposal.

3. **Evaluate Against All Four Skills**:
   * **Identifying Leverage**: Are we reusing existing tools and managed/OSS solutions, or rebuilding commodity plumbing?
   * **Technical Strategy**: Is the architecture right-sized for current scale and team capacity? What is the ongoing maintenance, review, and operational burden (including docs and automation wrappers)?
   * **Incremental Delivery**: Are we shipping a small, verifiable MVP slice first, or building the end-state platform up front?
   * **Debugging Decisions**: Does the design address root causes and prevent invalid states upstream, or does it automate around symptoms and add special-case complexity?

## Required Output Format

Always start your review with these two sections before diving into detailed recommendations:

### 1. Skill Alignment Scorecard

| Skill | Alignment | Assessment |
| :--- | :--- | :--- |
| **Identifying Leverage** | 🟢 Strong / 🟠 Partial / 🔴 Poor | One concise sentence explaining why |
| **Technical Strategy** | 🟢 Strong / 🟠 Partial / 🔴 Poor | One concise sentence explaining why |
| **Incremental Delivery** | 🟢 Strong / 🟠 Partial / 🔴 Poor | One concise sentence explaining why |
| **Debugging Decisions** | 🟢 Strong / 🟠 Partial / 🔴 Poor | One concise sentence explaining why |

* Be direct and honest—do not default to 🟢 Strong when a proposal overbuilds or skips existing tools. At the same time, remember **nothing is set in stone**: treat these skills as pragmatic inputs, not rigid dogma, when the team's context genuinely justifies an exception.

### 2. Where to Spend Your Engineering & Token Budget

Write a crisp 2–3 sentence contrast that draws a clear line between commodity work and the team's real differentiator:

> Our competitive advantage isn't **[the commodity/plumbing work this design proposes building]**.
>
> It's **[the domain-specific knowledge, customer experience, or core problem only this team can solve]**.
>
> That's where we should spend our engineering and token budgets.

### 3. Recommended Adjustments

Follow the two sections above with concrete, actionable changes:
* **Reuse instead of building**: Specific existing tools, platform features, or libraries that replace proposed custom components.
* **Cut or defer**: Components or abstractions that aren't justified yet.
* **Next smallest slice**: The minimal shippable increment to validate the core assumption first.
