---
name: finish-line
description: Define a compact, checkable Done means contract for a task, then continue with the active workflow.
disable-model-invocation: true
argument-hint: "[task]"
---

# Finish Line

Internal opt-in leaf skill. Sharpen completion before work begins. Preserve the
user's chosen workflow; do not become a router, planner, or orchestrator.

## Run

1. Read the full request and any explicitly named workflow.
2. Infer the smallest complete contract:
   - **Result:** observable outcome the user needs.
   - **Proof:** evidence that would falsify a false completion claim.
   - **Preserve:** behavior, scope, state, or authority that must remain unchanged.
3. Ask one focused question only when a missing choice would materially change
   the outcome. Otherwise use the safest reasonable interpretation.
4. Before acting, show one compact block:

   ```text
   Done means:
   - [observable result]
   - [required proof]
   - [preserved behavior or external-action boundary]
   ```

5. Continue immediately with the user's active workflow. If none is named,
   handle the task normally.

## Contract rules

- Use task-specific, observable language. Replace "verify fully" with the
  actual proof surface: focused test, browser, database, remote state, or
  deployment.
- Preserve the request's authority boundary. Investigation remains read-only;
  local implementation does not imply commit, push, PR, deployment, data
  mutation, or external messaging.
- Match proof to the claim. Source inspection proves source behavior; rendered
  UI needs browser evidence; persistence needs stored-state evidence; delivery
  needs remote or deployment evidence.
- Keep the block short. Usually three to five bullets. Omit irrelevant fields.
- Do not duplicate or override instructions from another active skill.

## Example

Input:

```text
$finish-line Fix the refresh spinner. Do not push.
```

Output before execution:

```text
Done means:
- Reproduce the refresh spinner and identify its exact root cause.
- Implement the smallest root-cause fix.
- Verify the same browser flow and preserve existing loading behavior.
- Leave remote state unchanged.
```

## Pre-flight

Before continuing, confirm the contract names a result, matching proof, and any
material preservation or authority boundary. Tighten vague bullets once; then
execute rather than turning contract writing into a planning phase.
