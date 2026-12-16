---
name: incremental-delivery
description: Ship value quickly by breaking work into small shippable slices, running fast experiments to resolve uncertainty, and avoiding analysis paralysis. Use when scoping projects, planning roadmaps, or unblocking uncertain technical decisions.
---

# Incremental Delivery

Maintain a bias for action, iterative delivery, and fast feedback loops.

## Core Principles

1. **Perfection Is the Enemy of Good**:
   * **The 90% Solution**: A working, safe 90% solution shipped today beats a theoretical 100% solution next month.
   * **Ship Small Slices**: Get working increments into `main` (or behind a feature flag) as soon as they provide value or validate an assumption.

2. **Bias Toward Experiments (EAFP)**:
   * **Test Assumptions Early**: Instead of debating edge cases in the abstract, build a small Proof of Concept (PoC) or spike to get real data.
   * **Fail Fast**: Treat quick, reversible failures as cheap learning.
   * **Handle Errors Cleanly**: Reliability comes from graceful failure handling and observability, not trying to predict every hypothetical scenario up front.

3. **Don't Fall into "We've Already Tried This"**:
   * **Context Changes**: Tools, models, libraries, and team needs evolve. What failed two years ago may be straightforward now.
   * **Re-evaluate with Current Facts**: Check whether the original blocker still exists before ruling out a simpler approach.

## Actionable Instructions for Agents

* **When scoping or planning work**:
  1. **Gather Context**: Read `docs/company_context.md` if present. If missing, infer constraints from the repo and offer to run the `interview-company-context` skill.
  2. Break large initiatives into small, independently verifiable, shippable increments.
  3. Identify the critical path to delivering user value and propose an MVP first.
  4. Clearly distinguish **reversible** decisions (make quickly and move on) from **hard-to-reverse** decisions (data schemas, public APIs, security boundaries—spend extra care here).

* **When blocked by uncertainty**:
  1. Propose a time-boxed spike or minimal PoC script to verify behavior instead of speculating.
  2. Validate the riskiest assumption first before building surrounding scaffolding.
