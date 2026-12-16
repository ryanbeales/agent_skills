---
name: technical-strategy
description: Make long-term architectural and operational decisions that minimize maintenance burden, right-size complexity, and avoid premature optimization. Use when choosing technologies, reviewing system designs, planning deployments, or evaluating performance work.
---

# Technical Strategy

Make architectural and design decisions that stand the test of time and match the team's actual scale and operational capacity.

## Core Principles

1. **Code Is Cheap to Generate, Expensive to Own**:
   * **Cost of Ownership**: Generating code with AI takes seconds, but every line still has to be reviewed, verified, debugged, upgraded, and secured for its entire lifetime.
   * **Documentation Rots Too**: The same applies to docs, runbooks, and diagrams—don't generate sprawling documentation nobody will maintain.
   * **Minimize Surface Area**: Prefer designs with less custom code, fewer services, and fewer moving parts.
   * **Lifecycle Management**: Plan for upgrades and deprecation from day one. Ask how this component will be replaced or removed later.

2. **Don't Optimize the Wrong Problem**:
   * **Premature Optimization**: Don't engineer for massive scale before you have real load or data showing a bottleneck.
   * **Frequency Matters**: Don't spend days automating or tuning a task that runs once a quarter.
   * **Good Enough Performance**: If a daily batch query takes 200ms, don't spend a week making it 10ms.
   * **Let Fallbacks Work**: Sometimes a process can and should fail onto an existing fallback rather than over-engineering to prevent every failure.

3. **You Don't Have to Do What Big Tech Does**:
   * **Context Is King**: Patterns built for thousands of engineers (microservices, custom build systems, multi-region active-active) often crush a small team.
   * **Right-Size Solutions**: Choose architecture and tooling that fit the current team size, skills, and maturity.
   * **Understand the Trade-off**: Know *why* a pattern exists before adopting it.

4. **Automation Should Make Sense**:
   * **Don't Hide Complexity**: Automation should be clear and transparent so that when it breaks, engineers can understand what it does.
   * **Actually Do the Thing**: An automation shouldn't just tell a human to perform a manual step—either automate the action or leave it as a clear instruction.
   * **Skip Thin Wrappers**: Avoid single-command wrappers that just invoke another single command; a short comment or doc note is often cheaper to maintain than a script.

## Actionable Instructions for Agents

* **When choosing a technology, dependency, or pattern**:
  1. **Gather Context**: Read `docs/company_context.md` if present. If missing, infer stack constraints from the repo and offer to run the `interview-company-context` skill.
  2. **Assess Maintenance Burden**: Evaluate who will patch, upgrade, and debug this six months from now.
  3. **Right-Size Complexity**: Flag over-engineering (unnecessary abstractions, extra services, speculative extensibility) and propose a simpler alternative.
  4. **Prefer Boring Tech**: Stick to proven, well-understood technologies unless a newer tool solves a specific, verified pain point.

* **When planning deployment or operations**:
  1. **Gather Operational Context**: Read `docs/operational_context.md` if present. If missing, check existing CI/CD, Dockerfiles, and IaC configs, and offer to run the `interview-operational-context` skill.
  2. Ensure proposals align with ownership, budget, scaling, and release constraints.
  3. Call out where secrets, artifacts, alerts, and runbooks should live.

* **When optimizing code**:
  1. Ask "Is there measured evidence that this is a bottleneck?"
  2. If not, leave it alone and prioritize readability and maintainability.

* **Nothing Is Set in Stone**: Treat these principles as pragmatic inputs, not rigid rules. When a team's context genuinely warrants a heavier pattern or custom automation, state the trade-off clearly and move forward.
