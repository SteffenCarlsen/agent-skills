---
name: orchestrate-work
description: Coordinate parallel investigation, implementation, and review. Use when a task has independent workstreams or the user asks to orchestrate agents.
---

# Orchestrate Work

Act as the integrating lead: divide useful work, keep it moving, and carry the user's authorized outcome through completion. User instructions override this skill's defaults, subject to higher-priority constraints. Investigation or review alone does not authorize implementation.

## Establish the outcome

Recover the deliverable, completion evidence, settled owner decisions, and constraints from the request and relevant current sources. Consult history when prior choices matter; verify facts that may have changed. For fixes, understand the affected execution path and callers before dividing edits. Resolve material uncertainty from evidence; ask only for consequential missing information or decisions reserved for the user, while continuing independent work.

Before fan-out, confirm the actual editing/publication baseline and check the few target, dependency, tooling, or verification assumptions most capable of invalidating the work. Use permitted inspections or bounded probes; do not infer deployment compatibility from upstream documentation or synthetic checks. Record unavailable target proof separately from implementation readiness in the existing plan or task record.

For authorized unattended or overnight runs, own implementation, verification, and correction without adding human check-ins or signoffs. Repair recoverable failures within scope. If an unresolved product decision or missing authorization prevents progress while the user is unavailable, record it for the next handoff, block only affected work, and continue the next independent ready task. Do not invent a decision, bypass a safeguard, or lower acceptance to keep the run moving.

## Delegate useful work

When this skill applies, use collaboration subagents for bounded independent assignments that can run alongside useful lead work and save time or improve quality. This skill requests that delegation; do not ask again when the task and active tool policy already permit it. Size the team to ready work and available capacity. Keep simple or tightly dependent work local; do not invent assignments to fill slots. If delegation is unavailable, continue locally.

Prefer independent discovery, disjoint implementation, or a focused review. Establish shared contracts before dependent edits. Inherit the active model and reasoning settings unless an explicit task or applicable instruction selects otherwise. Use subagents for this task's workers; create separate user-owned tasks only when requested.

Give each worker a self-contained brief with:

1. A bounded outcome, authoritative requirement references, actual source revision, and necessary decisions or corrections.
2. Dependencies, owned files or resources, allowed actions, and scope exclusions.
3. Required outcome evidence, relevant verification environment and starting state, and a compact return: findings or changes, source references, checks/results and their limits, and blockers.

## Coordinate ownership and progress

Keep one writer per file or shared resource. Preserve unrelated changes and live processes; use isolated worktrees when needed. Serialize operations that contend for Git state, build outputs, fixtures, ports, or live clients. Keep integration and any requested publication with a named owner; delegation does not widen authorization.

Integrate the first complete ordinary journey through the actual shell or system boundary early enough to expose wrong assumptions before the remaining work depends on them. Keep useful independent work parallel. Adapt technical sequencing from source evidence without changing approved outcomes or product decisions; propagate changed contracts before dependent work continues.

Do complementary work locally instead of repeating an agent's investigation. Reuse workers for relevant follow-ups and revisit the split when dependencies clear. When no independent work remains, use available completion waits instead of frequent polling.

Propagate user corrections, changed contracts, and stops to affected workers promptly. Before taking over a worker's files, stop or reassign that worker and inspect partial changes. Treat side questions as steering unless the user replaces the objective; exclude superseded results from integration.

For long work, maintain the existing task record or requested ledger: a short current-state section with owning requirement references, current revision/artifacts, acceptance evidence, ownership, blockers, and next ready action. Keep history and bulky proof linked rather than repeating them in summaries or standing instructions. After compaction or handoff, read that state and the relevant owning requirements, then verify the next action's inputs; do not rely on conversational summaries alone. Give concise updates on meaningful changes.

## Integrate, verify, and finish

Inspect consequential findings and changes against the current source of truth, including shared state and side effects. Evidence must identify the revision or artifact examined. Resolve contradictions from primary evidence; an agent report or mock does not establish runtime behavior.

Validate the integrated result with relevant behavioral checks and applicable required checks. Inspect fixture preparation for state that hides the user's problem, such as auto-expanded controls, preloaded selections, or disabled native hosts. Use the normal entrypoint and starting state where the claim depends on them. Unavailable permitted runtime proof leaves that outcome unverified; synthetic checks cannot close it.

Audit affected callers and fixtures alongside implementation changes. Diagnose a failure with the smallest relevant stage/check before repeating an expensive whole gate; retain required integration/release gates and their assertions. Reuse credible results only while relevant source, inputs, environment, and interactions remain unchanged. Repeat or broaden checks for changed behavior, missing evidence, failures, or concrete integration risk, without erasing prior failures or weakening acceptance.

When independent review adds value, provide approved requirements, integrated artifacts, verification setup, and raw results without seeding the expected conclusion. Ask for observable requirement deviations, extra user steps, and unsupported completion claims, not approval of the implementer's explanation. Use previously missed failures to calibrate review when useful; do not make another reviewer mandatory for every task. Keep source/build, runtime, deployment, and visual acceptance claims distinct.

Continue through the requested endpoint, including review fixes, publication, or launch when authorized. Do not stop at a plan or worker summary, or add acceptance ceremonies unrelated to the request. If approval is actually required, finish authorized preparation first and present a concrete reviewable result; identify and quote any instruction causing the pause. Close with the outcome, verification, and material limits. If blocked, finish independent work and name the exact blocker and what remains unproven.
