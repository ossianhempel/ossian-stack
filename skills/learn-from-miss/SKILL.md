---
name: learn-from-miss
description: "Encode a guardrail after a fixed defect or rule break slipped past existing checks — PR review feedback fixed, a diagnosed bug or post-merge failure, a recurring autoreview miss, or 'make sure this never happens again'. Climbs the trust pyramid (codebase, then deterministic check, then prose) and proves the guardrail."
---

# Learn From Miss

A finding caught after existing checks passed is one our guardrails missed. Close the class with the strongest guardrail that holds, then prove it catches the miss. Text that asks an agent to remember is the weakest guardrail; agents copy whatever the surrounding code does, so a weak guardrail becomes the next template.

Run after the fix exists.

## Inputs

Take one or more fixed findings, each with:

- the file, lines, and what was wrong;
- the **miss commit**, the state where it should have been caught:
  - Inline PR review comment: the reviewed commit (`originalCommit.oid` on GitHub, or the iteration source commit on Azure).
  - Review submission body: the reviewed commit (`commit.oid`).
  - Top-level PR comment: the PR head at comment time if known, else the newest PR commit preceding `createdAt`.
  - Diagnosed bug or post-merge failure: the pre-fix commit confirmed by the debugger's reproduction (inspect that pre-fix revision, not the fixed lines, if attributing an earlier introducing commit).
  - Pre-push review finding: the pre-fix state where local checks passed.

Verify a historical miss commit reproduces the failure before using it as a red baseline. If it cannot replay cleanly (shifted context, unpushed history), prove the guardrail against a focused reproduction of the bad pattern instead, or report it as not replayable.

## 1. Decide whether there is a lesson

Inspect what the repository already has first: active instructions, linter config, typecheck, test harness, hooks, CI workflows, `CODING_STANDARDS.md`, and any project-local checker, review prompt, eval suite, or learning workflow. If the repo's active instructions define its own miss-to-guardrail workflow, follow that instead of this one.

Take a finding only when it was **fixed** (not declined, dismissed, or awaiting a human decision) and is a **defect or rule break visible in the change**, not a typo, formatting preference, or an undecided product rule. If nobody has decided the rule, surface it to the user rather than guessing. Then classify:

- **One-off**: a local slip with no rule behind it, already covered by the fix and its regression test. The fix is enough; say why in one line.
- **Already guarded**: a check, standard, or instruction already covers this class, and it was not run, not loaded, or not followed. That is the finding. Wire or fix the existing guardrail, or raise it one tier and delete the text rule it replaces; never add more text beside text that was already missed. If it cannot be raised, say why.
- **Lesson**: anything else. State it as a *general* rule ("dedupe at the declared key"), never a hint about this case ("check `orders.id`"). A rule that only fits this case catches nothing next time.

## 2. Climb the trust pyramid

At every tier, extend the repo's existing mechanism before creating a parallel one; wiring an existing check that was never run is the win.

Take the first tier that prevents the class without false positives.

1. **Codebase (P1).** Change the design so the mistake has nowhere to live: a type that rejects the bad state, a signature or interface that makes the wrong call unrepresentable, a deeper module that owns the invariant, one owner instead of hand-synced copies, a canonical helper, the old way deleted. It is a design change, not a test. Use `codebase-design` for interface criteria and `refactoring` to carry it out without changing behavior.
   **Proof:** re-apply the original mistake on top of the change and watch it fail to compile, typecheck, or import, or have no place to go.
   **Scope:** if the right structural change reaches past the fix's own module boundary or would turn a narrow change into a broad refactor, do not widen the diff. Record it as a proposal, and also take the next tier now if one holds.
2. **Deterministic check (P2).** A machine can detect the class: a rule in the repo's own linter, a check script, a hook, a CI job, a schema or contract check. The error names the fix ("use `X` instead"). If existing code already violates the rule, ratchet: fail only on new occurrences or changed files, never sweep unrelated code here. Add a behavior test only when no static check can see the class and the fix's own regression test does not already lock it down; apply `principle-test-behavior-not-implementation`. A test per miss bloats the suite without raising the floor. If the repo's AGENTS.md or CLAUDE.md makes new test files opt-in, extend an existing test or check instead, or ask before creating a new test file.
   **Proof:** red on the miss commit (or the reproduced pattern), green on HEAD, through the same command local runs and CI use.
3. **Prose (P3).** Only judgment can catch it (cross-file consistency, an architectural boundary, an unwritten domain convention). Say in one line why P1 and P2 cannot hold it. Place the rule where the agent that needs it reads it: `CODING_STANDARDS.md` or the review prompt when the **reviewer** should catch it; path-scoped instructions, a skill, a domain doc, or `GLOSSARY.md` when the **author** should avoid it. Keep always-loaded project instructions to a single pointer line of last resort, and keep the rule general.
   **Proof:** if the repo has a review eval suite or eval harness, add a regression case on the miss commit, replay it without showing the reader the expectation, and require red before the edit and green after, with the suite's existing cases still green. Close a still-red replay at its cause once (the missing doc or the reader's prompt, without naming case-specific files) and rerun; a second miss goes to the user with both outputs. Without an eval harness, prose is unproven.

A tier without its proof is a proposal, not a guardrail. When a check or structure lands, delete any prose rule it now enforces, so the text does not linger as a weaker duplicate.

## 3. Land or propose

- **Honor caller authority.** Inherit the enclosing task's commit, push, and scope limits. In diagnosis-only or read-only runs, propose without editing or committing.
- **Proven** guardrails are committed with the work that triggered the miss, in their own commit(s) apart from the fix, per the repo's commit conventions, so a reviewer can inspect or revert them independently. Push with the caller's push.
- **Proposals** go to the user with the draft and the evidence so far, and land only after a yes: unproven prose and out-of-scope structural changes.
- **New repo-wide checks** (a lint rule or CI job that fails changes other people make): on a PR branch, commit it and flag it for human approval before merge, since the PR is the gate. On a direct trunk push with no merge gate ahead, it is a proposal unless already authorized.
- **Unattended callers** (`mode:pipeline`, release-freeze branches): never block on a question. Commit only small, proven, low-risk guardrails to the work's head and return everything else as proposals in the report.
- **Protect existing guardrails.** Never loosen an existing check or baseline entry here.

## 4. Report

For each finding: the lesson, the tier (P1, P2, P3, or one-off), the guardrail (file and rule, or eval case path), the proof (command and red/green result), the commit, and whether it landed or awaits a human. Also give, per landed guardrail, the findings it covers and a one-line `reply_note` a caller can post to each of them (for example "Also added a lint rule banning `X`, so this class now fails CI."). A caller that later drops the guardrail commit drops its notes too. One-offs are counted, each with its one-line reason.

Done when every finding handed in is a landed guardrail, a proposal with evidence, a question surfaced to the user (an undecided rule, or a replay that still missed), or a counted one-off.
