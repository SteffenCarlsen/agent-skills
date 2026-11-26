# Detailed implementation plans

Read this for a full design breakdown, several interacting subsystems, or an implementation-ready handoff. Scale the format to the design; omit fields and sections that carry no useful information. Existing project structure and the user's requested format take precedence.

## Recommended shape

1. **Outcome and authority:** requested result, owning design/decision references, actual editing/publication baseline, existing implementation, and boundaries already selected by the user. Keep newly proposed scope changes labeled as proposals.
2. **Execution overview:** what is ready now, material target/tooling assumptions and their evidence, the next dependent steps, and decision/external blockers. Distinguish implementation readiness from unavailable target verification. Include explicit deferrals without stopping independent work.
3. **Capability groups or phases:** name groups after the delivered outcomes. Use phases only when they express meaningful prerequisites or review gates; each should finish with something that can be demonstrated or inspected.
4. **Task cards:** sufficient detail to implement each ready task without guessing product behavior. Blocked cards name what is missing rather than disguising guesses as specifications. Keep their acceptance provisional where choices remain open. Check what each decision actually settles; for example, an export contract does not select the final asset inventory. Link any additional material question to the affected task without unnecessarily blocking independent work.
5. **Coverage and handoff:** map requirements to task IDs or evidence/deferment, identify real integration points, and state how relevant documentation will remain aligned. Include a dependency graph when the relationships are hard to see in a list.
6. **Outstanding questions:** the final section. Give every unresolved material choice an ID, its effect, the task IDs it blocks, and a recommendation with tradeoffs when useful. Link existing question records rather than creating competing authorities.

## Task card

```markdown
### T01 - [Observable outcome]

Status: [existing project status]
Source: [requirement/decision ID and source section]
Depends on: [task IDs, question IDs, or explicit external condition; otherwise none]

Outcome: [What the user, system, or reviewer can observe when this is done.]

Change: [Reuse X; modify Y; create Z only where needed. Link relevant existing paths and label proposed ones.]

Acceptance:
1. [Concrete normal behavior and observable result.]
2. [Relevant failure/state/compatibility condition, if applicable.]

Verification: [Smallest relevant check, target/runner and normal starting state where material; fixture limitations or unavailable proof. Distinguish planned checks from observed results.]

Boundary or open decision: [Only if it materially constrains this task.]
Documentation: [Affected canonical record and required update, when applicable.]
```

Add interface/input/output details for a real cross-system contract. Add migration or rollback notes for an actual data or compatibility transition. An owner/file area is useful for parallel handoff; it is not a reason to assign agents automatically. Omit invented estimates and duplicated context.

## Status and evidence

Reuse existing status names. If none exist, a small vocabulary is sufficient:

| Status | Meaning |
|---|---|
| Ready | Required decisions, prerequisites, and permitted implementation path are settled. It has not started. |
| Blocked | A named task, decision, external input, or allowed-access constraint prevents this task from starting or finishing. |
| In progress | Work has started; acceptance is not yet satisfied. |
| Implemented, unverified | The change exists, but required outcome evidence is missing. |
| Complete | Acceptance for this task's stated deliverable is supported by the required evidence. |
| Deferred | Intentionally postponed by an explicit decision; retain its rationale and return condition if known. |

Use these only as needed. A simple two-task checklist does not need a status table. Record evidence and its limit alongside status; do not translate "compiles" into "works live." A plan artifact may be complete with open questions, while the affected implementation tasks remain blocked.

## Dependency presentation

`Depends on` always lists prerequisites of the current task. Use exact stable IDs, not titles that will drift. Distinguish prerequisites from a suggested ordering and link external prerequisites to an inspectable record.

If using Mermaid, define the arrow direction in the document, for example **prerequisite -> dependent**. Use that same direction throughout. Derive any "unblocks" summary from the same relationships. Check all IDs and cycles, including indirect cycles; a gate loop is a planning problem to expose, not proof that everything must be serialized.

Parallel work needs both dependency independence and compatible edit ownership. Two tasks that modify one shared contract may need an agreed contract first or sequential integration even if their visible outputs differ.

For an unattended handoff, use this same plan to identify the first complete ordinary journey, its integration/verification point, and the next independent ready work if a decision or external dependency blocks it. Milestones are agent-owned check-and-repair points, not added human approvals. Technical sequencing may adapt to source evidence while approved behavior, safeguards, and scope remain fixed.

## Coverage without bureaucracy

For a substantial plan, a small matrix prevents omissions:

| Requirement / source | Task or existing evidence | Readiness / question |
|---|---|---|
| Approved behavior | T01 | Ready |
| Existing behavior | Source path plus relevant observed proof | Satisfied only to the extent demonstrated |
| Unsettled behavior | T02 | Blocked by Q01 |
| Explicitly postponed behavior | Existing deferment ID | Deferred; preserve the selected return condition |

Trace the accepted design, including failure behavior and cross-system dependencies, rather than adding a row for every file. For migrations, include source-linked ordinary legacy journeys and any approved changes. Verification-only work can close an evidence gap without reimplementation. Review fixture setup for assumptions that bypass the user's real starting state; a helper-prepared state cannot prove first-open behavior. Revisit completion when relevant requirements or inputs change, preserving prior evidence and identifying what needs rechecking.

## Avoid the two common failures

1. **Deciding by decomposition.** Turning "combat model unresolved" into "implement this guessed damage formula" silently makes a product decision. Keep the formula task blocked, record the question, and identify any already approved local interaction or validation slice that can proceed independently. Candidate values may be labeled test fixtures only when that use is authorized; fixtures do not settle the design.
2. **Blocking by association.** An unanswered retention question may block historical trend storage while leaving an approved current-state display ready. Specify the real dependency instead of declaring the entire dashboard blocked. If the current-state display also needs a missing data contract, that prerequisite still applies.

## Question entry

```markdown
## Outstanding questions

1. **Q01 - [Decision required]**
   Why it matters: [behavior, contract, or scope affected]. Blocks: [exact task IDs].
   Known: [confirmed constraints and existing answers].
   Options: [materially different choices]. Recommendation: [choice and tradeoff], if evidence supports one.
   Owner/status: [existing decision owner; unresolved, delegated, or explicitly deferred].
```

Keep this register at the bottom of a detailed plan. Ask the smallest dependency-ordered batch that moves the design forward when an answer is needed. Do not re-ask settled questions, quietly convert a recommendation into a choice, or stop preparing independent parts of the plan while awaiting answers.
