---
name: interview-company-context
description: Interview the user to establish organizational context, tech stack, and build-vs-buy strategy, generating docs/company_context.md. Use when setting up a project for Staff-level architectural guidance or when company context is missing or outdated.
---

# Company Context Interview

Generate or update `docs/company_context.md` so other skills (`identifying-leverage`, `technical-strategy`, `incremental-delivery`, `debugging-decisions`) can ground their recommendations in your organization's actual context.

## Steps

1. **Inspect Existing Context First**:
   * Check if `docs/company_context.md` already exists. If it does, read it and ask the user which sections need updating.
   * Scan the repository (manifests like `package.json`/`pyproject.toml`, Docker/IaC files, CI workflows, `AGENTS.md`, `README.md`) to pre-fill anything obvious (languages, CI/CD, cloud/IaC, data stores) so the user doesn't have to repeat what's already in the repo.

2. **Gather Missing Information**:
   * Present any inferred facts for quick confirmation, then ask only the remaining questions in **3–4 short, grouped prompts** so the user isn't overwhelmed.

   **Group 1: Strategy & Business**
   * **Core Business**: What is the primary product or value proposition? What directly drives business value vs. supporting infrastructure?
   * **Strategic Focus**: What is the current top engineering priority? (e.g., speed to market, reliability, cost reduction, scale)
   * **Build vs. Buy**: What is the organization's stance on adopting SaaS / managed services / OSS vs. building in-house?

   **Group 2: Infrastructure, Platforms & Existing Tools**
   * **Cloud & Hosting**: Which cloud provider or hosting model do you use? (AWS, GCP, Azure, Cloudflare, Vercel, on-prem/hybrid?)
   * **Deployment / Orchestration**: How are apps run? (Kubernetes, serverless, containers/PaaS, VMs?)
   * **IaC & Data Stores**: What IaC tools (Terraform, OpenTofu, Pulumi, CDK) and standard databases/queues/caches are already in use?
   * **Existing Paid / Internal Platforms**: What tools or platforms do you already pay for or operate that new solutions should leverage first?

   **Group 3: Development & CI/CD**
   * **Local Environment**: What does local dev look like? (OS, Docker/DevContainers; full local stack, mocks/stubs, or remote dev environments?)
   * **CI/CD**: What CI/CD system is used? (GitHub Actions, GitLab CI, Buildkite, etc.)
   * **Change Constraints**: Are there deployment windows, approval gates, or change freezes?

   **Group 4: Observability, Standards & Compliance**
   * **Observability**: What tools handle logs, metrics, and traces? (Datadog, Grafana/Prometheus, OpenTelemetry, Sentry, etc.)
   * **Languages & Frameworks**: What are the blessed primary and secondary languages/frameworks?
   * **Compliance & AI Policies**: Are there regulatory or data constraints (SOC2, HIPAA, PCI, GDPR, data residency, approved vendors)?

3. **Create or Update `docs/company_context.md`**:
   Write the file using this structure (omitting or marking unknown items clearly):

   ```markdown
   # Company Context

   ## 1. Core Business & Strategy
   - **Value Proposition**: [Description]
   - **Strategic Priorities**: [Priorities]
   - **Build vs. Buy Stance**: [Philosophy]

   ## 2. Infrastructure & Existing Platforms
   - **Cloud & Hosting**: [Provider]
   - **Orchestration**: [Platform]
   - **IaC**: [Tooling]
   - **Data Stores**: [Stores]
   - **Existing Tools to Leverage**: [Platforms/SaaS already available]

   ## 3. Development Process
   - **Local Env**: [OS/Tools/Strategy]
   - **CI/CD**: [System]
   - **Languages & Frameworks**: [Primary/Secondary]
   - **Change Constraints**: [Windows/Gates]

   ## 4. Operations & Standards
   - **Observability**: [Tools]
   - **Compliance & Constraints**: [Requirements]
   ```

4. **Confirm**:
   * Show the user a brief summary of what was written to `docs/company_context.md` and note that it can be reused across projects or copied to global agent configuration.
