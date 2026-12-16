---
name: interview-operational-context
description: Interview the user to establish operational context (ownership, on-call, resources, release flow, and environments), generating docs/operational_context.md. Use when preparing a service for production or when operational constraints are missing or outdated.
---

# Operational Context Interview

Generate or update `docs/operational_context.md` so architectural and deployment decisions align with how the software is actually run and supported.

## Steps

1. **Inspect Existing Context First**:
   * Check if `docs/operational_context.md` already exists. If it does, read it and ask the user which sections need updating.
   * Check the repository (CI/CD workflows, Dockerfiles, Kubernetes/Terraform/deploy configs, `CODEOWNERS`) to pre-fill anything already defined.

2. **Gather Missing Information**:
   * Confirm any inferred details, then ask remaining questions in **3–4 grouped prompts**.

   **Group 1: Ownership & Support**
   * **Owner**: Who owns this service (team or individual)?
   * **On-Call**: Is there an on-call rotation, and what triggers pages?
   * **Alerting & Comms**: Where do alerts and operational notifications go? (Slack, PagerDuty, Opsgenie, email?)

   **Group 2: Resources, Budget & Scaling**
   * **Budget**: Are there strict cost constraints or budget ceilings?
   * **Resource Profile**: Is the workload CPU-, memory-, I/O-, or storage-heavy?
   * **Traffic & Scaling**: Is traffic steady, bursty, or batch? How should it scale (horizontal replicas, serverless, autoscaling rules, process managers)?
   * **Unknowns**: If sizing or load profiles are unknown, is there historical telemetry (Grafana, CloudWatch, Datadog), or should we track a load-testing task?

   **Group 3: Release, Artifacts & Secrets**
   * **Release Flow**: How do changes ship? (manual deploy, automated on merge, canary, blue/green, feature flags?)
   * **Artifact Registry**: Where are build artifacts or container images published? (GHCR, ECR, Artifact Registry, Docker Hub, etc.)
   * **Versioning**: What is the versioning strategy? (SemVer, date-based, commit SHA?)
   * **Secrets & Sensitive Data**: How are secrets and PII handled? (Vault, AWS/GCP Secrets Manager, K8s External Secrets, env vars?)

   **Group 4: Environments**
   * **Environments**: What environments exist (dev, staging, prod) and what are their entry points or URLs?
   * **Regions & Residency**: Which regions is this deployed to, and are there data residency rules?

3. **Create or Update `docs/operational_context.md`**:
   * Record any sizing or readiness unknowns under **Production Readiness & Discovery** as actionable checkboxes.

   ```markdown
   # Operational Context

   ## 1. Ownership & Support
   - **Owner**: [Team/Person]
   - **Alerts / Contact**: [Channel/Tool]
   - **On-Call**: [Policy]

   ## 2. Resources & Scaling
   - **Budget**: [Constraints]
   - **Resource Profile**: [Requirements]
   - **Scaling Strategy**: [Horizontal/Vertical/Serverless]
   - **Traffic Pattern**: [Steady/Bursty/Batch/Unknown]

   ## 3. Release & Publishing
   - **Release Flow**: [Process]
   - **Registry**: [Target]
   - **Versioning**: [Strategy]
   - **Secrets & PII**: [Method]

   ## 4. Environments
   - **Production**: [Details]
   - **Staging**: [Details]
   - **Regions**: [Location]

   ## 5. Production Readiness & Discovery
   - [ ] [Unknown or pre-launch verification item]
   ```

4. **Confirm**:
   * Summarize what was written to `docs/operational_context.md` and highlight any open discovery checkboxes.
