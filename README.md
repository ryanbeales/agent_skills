<div align="center">
  <img src="logo.svg" alt="Elevation of Skills Logo" width="150" />
</div>

# Organizational & Operational Agent Skills

A portable set of [Agent Skills](https://agentskills.io/) that guide AI coding agents to build software aligned with your organization's goals, existing tools, and operational reality. Based on ["Zen of the Staff Engineer"](https://www.linkedin.com/pulse/zen-staff-engineer-ryan-beales-7hsrc/).

The original article outlines guiding principles for deciding *what* and *how* to build software with organizational and operational context in mind. This repository packages those principles as skills so AI agents apply the same judgment automatically.

## Core Philosophy

* **Align with the core business**: Consider the organization's value stream—does this work move a metric that actually matters (revenue, cost savings, retention), or is it supporting infrastructure?
* **Use what you already have, then buy before building**: Audit your existing stack and paid/managed tools first, then prefer established libraries or services over custom builds. Even if an agent can generate a replacement in minutes, you still have to review, verify, secure, and maintain that code in perpetuity. Let *someone else* spend their maintenance and token budget on commodity software.
* **Code is cheap to generate, expensive to own**: Every line of code carries ongoing review, debugging, and upgrade cost—whether written by a human or an AI. `docker run redis` (or a managed service you already run) is *far* simpler than maintaining a bespoke clone.

AI makes it trivially easy to build software now. The hard part is deciding *whether you should*. Just because an agent can rewrite Postgres or build a C compiler from scratch doesn't mean you should. We make these buy-vs-build trade-offs instinctively when reaching for a library; these skills push AI agents to do the same.

## Included Skills

All skills follow the open `.agents/skills/<name>/SKILL.md` standard (progressive disclosure: agents only read the lightweight `name` and `description` until a skill is relevant).

### Decision & Design Skills
* **`design-review`** — Reviews a design, RFC, or implementation plan against all four core skills, outputting a standardized 🟢/🟠/🔴 **Skill Alignment Scorecard** and a **"Where to Spend Your Engineering & Token Budget"** contrast statement.
* **`identifying-leverage`** — Audits tools you already have, pushes back on reinventing commodity components, and keeps custom code focused on core business differentiators.
* **`technical-strategy`** — Evaluates long-term maintenance cost, right-sizes architecture to team scale, and avoids premature optimization.
* **`incremental-delivery`** — Breaks work into small shippable slices, uses quick spikes/PoCs to resolve uncertainty, and distinguishes reversible vs. hard-to-reverse decisions.
* **`debugging-decisions`** — Focuses on root causes over band-aids, avoids special-case "unicorn" code paths, and applies a scoped Boy Scout Rule.

### Context Interview Skills
Instead of legacy workflow files, the context interviews are standard skills—you can invoke them directly as slash commands (e.g., `/interview-company-context`) or let an agent suggest them when context is missing. They also scan your repo first to pre-fill what's already obvious.

* **`interview-company-context`** — Generates `docs/company_context.md` covering core business, strategic focus, build-vs-buy stance, existing platforms/tools to leverage, cloud/IaC/CI/CD, observability, and compliance. Informs agents on *what and how to build*.
* **`interview-operational-context`** — Generates `docs/operational_context.md` covering ownership, on-call/alerting, budget/scaling, release flow, secrets/PII, and environments. Informs agents on *how to run* what gets built.

## Usage

### 1. Copy into a project (cross-agent standard)
Copy `.agents/skills/` into the root of your repository. By late 2026, `.agents/skills/<name>/SKILL.md` is the shared convention recognized across major coding agents, including:
* **Google Antigravity & Gemini CLI** (`.agents/skills/`)
* **Claude Code** (`.agents/skills/` or `.claude/skills/`)
* **Cursor** (`.agents/skills/` or `.cursor/skills/`)
* **GitHub Copilot & Codex** (`.agents/skills/`)

### 2. Install globally (reuse across all projects)
Once you've generated `docs/company_context.md` and `docs/operational_context.md` (or if you want the skills available everywhere), you can place them in your agent's global skills directory:
* **Google Antigravity / Gemini CLI**: `~/.gemini/config/skills/`
* **Cross-agent / Codex / Cursor**: `~/.agents/skills/`
* **Claude Code**: `~/.claude/skills/`

### 3. On-demand design review (no install required)
You can also reference this repository directly during a design or architecture review in any project:

> *"I align my engineering decisions with `github.com/ryanbeales/agent_skills`. Given our latest design, can we walk through those skills to see if this matches what we should be doing—and whether we can use tools we already have?"*
