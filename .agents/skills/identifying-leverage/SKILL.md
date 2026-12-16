---
name: identifying-leverage
description: Prioritize high-leverage work by auditing existing tools, preferring established solutions over custom builds, and focusing on core business differentiators. Use when proposing designs, reviewing architectures, planning features, or making build-vs-buy decisions.
---

# Identifying Leverage

Think like a Staff Engineer: focus engineering effort on core business differentiators and avoid "Not Invented Here" syndrome.

## Core Principles

1. **Use What You Already Have First**:
   * **Audit Existing Stack**: Before writing code or adding a new dependency, inspect the repository, infrastructure, and tools/services the team already pays for or operates.
   * **Extend Before Adding**: A built-in feature of an existing platform (database, cloud provider, CI, observability tool) almost always beats a custom service or new vendor.

2. **Someone Else Has Already Solved This**:
   * **Search First**: Look for mature libraries, managed services, or open-source tools before building from scratch.
   * **Don't Reinvent the Wheel**: If an existing solution covers 90% of the need, use it. Community maintenance and battle-tested edge-case handling are worth working around the remaining 10%.
   * **Standard over Custom**: Prefer industry-standard protocols and tools over bespoke implementations (e.g., OAuth2/OIDC providers over custom auth).
   * **Reframe Unsolved Problems**: If nobody has solved your problem, check whether you're framing it in a non-standard way—changing the parameters so the problem fits an established pattern (or disappears entirely) is often better than a custom build.

3. **Know the Core Business**:
   * **Focus on Differentiators**: Reserve custom software for problems unique to the organization's value proposition.
   * **Buy vs. Build**: Treat generic capabilities (auth, billing, queues, logging, feature flags) as commodities—buy or adopt managed/OSS solutions.
   * **Maximize Impact**: Ask "Does this directly improve the product for users or the business?" If not, take the simplest reliable path.

## Actionable Instructions for Agents

* **When asked to design, review, or implement a feature**:
  1. **Gather Context**: Read `docs/company_context.md` if present. If missing, infer what you can from the repo (manifests, infra configs, `AGENTS.md`, READMEs) and offer to run the `interview-company-context` skill to capture full context.
  2. **Audit Existing Capabilities**: Check whether tools, libraries, or platform features already in the stack can solve the problem with configuration or minimal glue code.
  3. **Search External Solutions**: If nothing in-stack fits, check for well-maintained OSS libraries or managed services.
  4. **Recommend Before Building**: Present the reuse/buy option with trade-offs (maintenance, edge cases, token/review overhead). Only build custom if no suitable option exists or the user explicitly wants a custom implementation.

* **When reviewing or designing a system**:
  1. Separate **commodity** components (auth, database, queues, observability, scheduling) from **core** business logic.
  2. Push back on custom implementations of commodity components and propose standard/existing alternatives.
  3. Explicitly state the contrast in 2–3 sentences: *"Our competitive advantage isn't [commodity plumbing]. It's [core domain differentiator]. That's where we should spend our engineering and token budgets."*
  4. Concentrate design depth and code effort on the core differentiators.

* **Nothing Is Set in Stone**: These are guides, not dogma. Sometimes building a small piece yourself is genuinely faster or cleaner than adopting a heavy dependency—just make that trade-off consciously.
