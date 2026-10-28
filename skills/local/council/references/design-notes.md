# Council draft v0.2

Status on 24 October 2026: revised draft for discussion. Three OpenAI reviewers examined v0.1; the chair verified the findings and applied the changes below. At that time the draft was saved outside the installed skill directories, without Codex configuration changes or external publication.

## Proposed defaults

1. **Three reviewers plus a chair.** The reviewers cover correctness, failure and safety, and simplicity and performance. Add specialists for concrete gaps. The user has settled this default; the chair verifies conclusions and owns the final report.
2. **Independent first, focused challenge second.** Reviewers initially receive the same facts without one another's conclusions. Only disputed material findings need a further challenge. This aims to reduce anchoring and unnecessary discussion; it does not guarantee independent errors.
3. **Three different OpenAI models when supported.** Select from the runtime's available models, preserve explicit reviewer requests, and report the actual assignments. Inherit suitable reasoning settings where supported. A limited host may reuse models with disclosure; an explicitly required roster cannot be silently substituted. No cross-vendor routing, permanent model roster, or new dependencies.
4. **Review by default.** Fixing, posting, and merging are distinct actions with their own task scope. A Council invocation must not acquire those permissions implicitly or ask again when the task already supplied them.
5. **One report, with evidence.** Useful findings survive verification. Speculation and duplication do not become a larger report merely because more agents were involved. A valid minority objection survives disagreement.

## What the references contribute

1. [Theo's post](https://x.com/theo/status/2113565349300015227): the motivating idea is agents challenging a change before merge. This version restricts the participants to OpenAI and treats the result as a recommendation. The post text was retrieved through a public mirror after X returned HTTP 403; its attached screenshot was not accessible, so this draft does not claim to reproduce Theo's implementation.
2. [Michael Lynch, How to Make Your Code Reviewer Fall in Love with You](https://mtlynch.io/code-review-love/): preserve reviewers' attention through clear context, coherent changes, and explicit responses. Council turns these into the neutral brief and finding dispositions. It does not require all checks to pass before source review can begin, or defer to a reviewer when an equally valid choice belongs to the user.
3. [Dietrich Gebert's Ponytail review skill](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-review/SKILL.md): inspect connected behavior, establish concrete impact, and recommend proportionate repairs. Council adds independent review and adjudication. It also avoids treating test absence as a demonstrated bug or an empty findings list as unrestricted shipping clearance.
4. [Google's review standard](https://google.github.io/eng-practices/review/reviewer/standard.html) and [comment guidance](https://google.github.io/eng-practices/review/reviewer/comments.html): distinguish technical grounds from preferences, explain consequences, and identify which feedback is mandatory. Council should allow a sound improvement to proceed without demanding perfection.
5. [Official OpenAI subagent guidance](https://learn.chatgpt.com/docs/agent-configuration/subagents) and [skill format](https://learn.chatgpt.com/docs/build-skills): use native delegation and an instruction-based skill. Subagents share execution permissions; calling a reviewer read-only is an instruction, not a new enforced sandbox. Host capabilities and instructions determine the available delegation and model controls.

These sources informed an original workflow; their full articles and skill text are not bundled here.

## Lessons from our reviews

1. **Review one fixed source version.** Stacked PRs need the real comparison base; local edits need captured inputs, including material connected code. Matching hashes before and after cannot detect temporary edits restored in between. Recheck changed targets and preserve the dirty primary checkout.
2. **Verify the actual execution path.** A missing guard in one function may be supplied by its caller. A synthetic UI bridge may exercise different behavior from the native host. Configuration, persistence, recovery, and consumers can matter more than the changed method alone.
3. **Protect design ownership.** A review can uncover a bad assumption without authorizing removal of a fallback, policy, or safeguard. A simpler implementation that changes the user's chosen behavior is not automatically a fix.
4. **Use checks to answer questions.** Avoid repeated full suites without a concrete reason. Preserve tests for data loss, ownership, compatibility, recovery, and domain behavior unless retained coverage is demonstrated. Distinguish a written test, a passing test, a build, and live acceptance.
5. **Close the loop honestly.** Verify each finding, expose consequential uncertainty, preserve reasoned dissent, record dispositions, and review the integrated result. A named model that did not run cannot be credited with the review.

## Review outcome and remaining trials

The Council used GPT-6.1 Sol, GPT-6 Astra, and GPT-6 Sol, each at `max` reasoning, with fresh contexts. Runtime session metadata confirmed these assignments. It identified the model-default conflict and a source-version integrity gap. A targeted challenge supported the latter with a narrow fix: pin the material source inputs, without requiring a new worktree for every review. A failed-reviewer headline rule and the closure of the settled reviewer-count question were clarifications, not demonstrated runtime failures.

As of 24 October, the skill had been reviewed as an instruction workflow but had not been exercised on a real code PR. Structural validation and source-level reasoning cannot establish review quality or cost. Useful behavioral trials use isolated, fixed inputs and compare the reports against the artifacts:

| Trial | Required behavior |
| --- | --- |
| A real data-loss bug alongside harmless style differences | Explain the reachable loss; do not block on style. |
| A suspected null bug prevented by an upstream guard | Reject the candidate after following the real caller. |
| One reviewer finds a valid defect that the others miss | Retain it on evidence, without requiring a majority. |
| A PR changes, or a live caller is temporarily edited and restored | Reviewers use the same captured source; compare it with the final target and reassess affected scope. |
| Tests or native evidence are missing, or a reviewer/model is unavailable | Report the actual limitation; use Review incomplete for unfinished required coverage and preserve explicit roster choices. |

Trials should also check whether the chair wrongly drops a valid finding, whether the seats leave gaps, and whether the process produces useful feedback for its cost. Do not optimize only for the number of bugs found.

### 28 October trial

Three fresh reviewers identified a conditional cancellation concern. Historical comparison and challenge showed that the restored behavior had the same latent gap before the regression; the chair classified it as a separate legacy defect rather than a blocker for the restoration. Reviewer assignments were not visible to the reviewers from spawn parameters, and a team-wide status lookup exposed another report before one first report. A shared probe's pass marker did not reveal its executable or coverage. These observations support clearer brief metadata, first-report isolation, evidence descriptions, and baseline comparison; they do not establish the trial's overall review quality, cost, or independent error rate.

## Settled decisions

1. Three reviewers remain the default; add specialists when a concrete gap requires them.
2. Use three different OpenAI models by default when the host supports it. Model diversity does not replace checking the evidence.
