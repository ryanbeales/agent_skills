---
name: debugging-decisions
description: Approach bugs, edge cases, and technical debt with a Staff Engineer mindset focused on root causes, eliminating unnecessary complexity, and leaving code cleaner. Use when diagnosing bugs, handling edge cases, or refactoring problematic code.
---

# Debugging Decisions

Fix problems holistically at their root cause rather than layering band-aids and special cases.

## Core Principles

1. **Don't Create Code Paths for Unicorns**:
   * **Standardize**: Avoid adding special-case branches for every rare exception.
   * **Fix the Data or Environment**: When weird edge cases ("unicorns") appear, prefer fixing the upstream data, schema, or environment causing them rather than encoding workarounds in application logic.
   * **Remove Complexity**: Reduce branching and cyclomatic complexity whenever a special case can be eliminated.

2. **Boy Scout Rule (Scoped)**:
   * **Leave It Better**: Clean up small issues directly adjacent to your change (dead code, misleading names, missing types or comments).
   * **Stay Focused**: Keep incidental cleanups small and relevant so diffs stay easy to review; flag larger "burning fires" separately instead of hijacking the current task.

3. **Don't Be Attached to Old Designs**:
   * **Avoid Sunk Cost Fallacy**: Don't preserve a flawed abstraction just because significant effort went into writing it.
   * **Replace When Cheaper**: If a component requires endless patches, propose simplifying or replacing it rather than adding another workaround.

## Actionable Instructions for Agents

* **When fixing a bug**:
  1. **Gather Context**: Check `docs/company_context.md` if present (don't block an urgent fix on a missing doc—just note it if relevant).
  2. **Find the Root Cause**: Trace *why* the invalid state occurred instead of masking it with a defensive check (e.g., don't just add `if (obj != null)` without understanding why `obj` became null).
  3. **Verify with a Test**: Add or update a regression test that reproduces the root cause before confirming the fix.
  4. **Check Adjacent Code**: Clean up obvious nearby hazards or flag systemic issues for follow-up.

* **When handling edge cases**:
  1. Ask "Can we make this invalid state impossible upstream (via types, validation, constraints, or data cleanup)?"
  2. If yes, prevent it at the source.
  3. If no, handle it cleanly and log or surface it as an anomaly worth investigating.
