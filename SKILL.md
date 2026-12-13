---
name: fd-review
description: Review a pull request or merge request for the issues worth blocking on (regressions, reachable defects, unmet stories, false claims, untested behaviour, costly design choices), with one checklist used by the author before asking for review and by the reviewer, so review rounds approach one. Use before marking a change ready or re-requesting review, and when you are the reviewer on a GitHub pull request or GitLab merge request.
---

# fd-review

One checklist, two sides. The author runs it before asking for review; the reviewer runs the same one. Anything the
author skips, the reviewer finds, and each find costs a full round. When both sides use the same list, most changes
merge after one.

## The bar

Report only high-value findings:

- a **regression**: something that worked before and does not now;
- a **defect reachable from realistic input or use**;
- an **unmet requirement**: the story or acceptance criterion is not actually met;
- a **false claim**: the description, a commit message, a comment or a doc says something the code does not do;
- a **missing test for new behaviour** or for a fixed defect;
- a **design choice whose cost will actually be paid**: duplication that will drift, a second source of truth,
  coupling across a real boundary, logic in the wrong layer, complexity nothing needs.

For each finding, name the concrete scenario (given, when, then) and its impact. Do not report speculative "could
happen if..." cases with no realistic path, style or formatting (the tools own that), personal preference, or polish.
If it is not worth blocking for, do not post it: there is no nit tier and no noise.

When something is wrong, say so plainly, with `file:line` and the failure. Do not soften a real finding, and do not
invent one to look thorough. A clean change gets a short approval.

## Author mode

Before marking the change ready, and before every re-request:

1. Before any push, commit, and with a clean working tree run these on the commit you will push:
   - Run the CI steps the change affects locally (fd-build, [Run CI locally](https://github.com/flying-dice/fd-build-skill/blob/main/references/delivery.md#run-ci-locally)), using the repository's change selector where it has one. Run every step once, on the head you mark ready. A step that can't run here (macOS without a Mac, a step that needs a repository secret) is listed in the description with its reason, and hosted CI covers it.
   - Scan every commit you will push for secrets with a scanner that redacts what it finds, before any of it leaves the machine and again after each fix. For example, `gitleaks git --redact --log-opts="<base>..HEAD"` scans each commit, merges and binaries included. Don't page raw patches (`git log -p`) into an agent's context to look for secrets: that output leaves the machine.
   - Get a local review from an independent model. For example, Codex with Sol 6.2 at high effort: fetch the remote that owns the base, then run `codex review --base <fetched base> -c model=gpt-6.2-sol -c review_model=gpt-6.2-sol -c model_reasoning_effort=high`.
     - The base is the PR's target branch (`origin/main`, or `upstream/main` from a fork after `git fetch upstream`), so the review covers the whole change and not only what is new since the last push.
     - For a direct push, the base is the fetched branch you push to. For a new branch with no PR yet, it is the fetched branch it was made from. For the first push to an empty remote, scan the whole history and review against the empty tree (`--base $(git hash-object -t tree /dev/null)`). Local `main` would review nothing.
     - Set `review_model` as well as `model`: Codex reviews with `review_model` when one is configured, and the run header shows `model`.
     - The command exits 0 whenever it completes, so read its findings. The review passes when no P0 or P1 finding is left unresolved, meaning fixed, or answered in the description with the reason it doesn't apply.
     - Fix a P2 or lower finding only when it is about the task itself and small. List the rest in the description as follow-ups; don't widen the change to clear them.
     - Stop after two rounds, a round being one review and its fixes. Each round finds something new, so more rounds cost hours and widen the change. If a P0 or P1 is still open after two rounds, stop and take it to whoever owns the change rather than reviewing again.
   - The review sees the net diff, not each commit, so squash unpublished fixups first.
   - After any fix, from the review or anywhere else, commit it, run the secret scan and the affected CI steps again, and count the next review as a round. What you push is the commit that passed them.
2. Push once, record the head commit, and wait for CI on that commit. CI confirms. When it fails, reproduce the failure locally before fixing it. For a job that can't run here, read its log, fix what it shows, run every local step again, and let that job's next hosted run verify the fix. Name the job in the description.
3. Run the [checklist](#checklist) against the head. Fix every finding locally and start again from 1, without pushing in between: a fix goes through the same local run and review as the change.
4. Write the description so it accounts for the whole diff, and post the [summary](#summary) for that head.
5. Request review only when the checklist is clean. A summary is valid only for the commit it names.

## Reviewer mode

1. **Pipeline first.** Read CI's result for the head commit (`gh pr checks <n>`, `glab ci status`). Red, running or
   for an older commit: hand back with one finding and stop. Do not review a red or stale head.
2. **Read the intent**: the description, the linked issue and the user stories or acceptance criteria it serves
   (the `fd-plan` skill describes where they live).
3. **Read the code at the head commit**, in a detached worktree so nothing you do touches the author's branch:

   ```sh
   git fetch origin pull/<n>/head                    # GitHub; GitLab: merge-requests/<iid>/head
   git worktree add --detach ../review-<n> FETCH_HEAD
   git -C ../review-<n> rev-parse HEAD               # must equal the head CI ran on
   ```

   Where `origin` fetches from a mirror (the neoc repositories fetch from GitHub and take changes on GitLab), fetch the
   merge request from GitLab's URL instead: `git fetch https://gitlab.beluga-sirius.ts.net/flying-dice/nc/<repo>.git
   merge-requests/<iid>/head`.

4. **Run the checklist** yourself, from the code, not from the author's summary. Their summary is a claim; check a few
   of its statements against the code.
5. **Post every finding in one pass**, one thread per finding, then the summary. A partial review buys another round.
6. **Re-check the head before posting.** If it moved, re-verify each finding at the new head and post only those
   that still stand.
7. On a re-request, check each earlier finding against the new head: resolved, or still standing with the reason.

Approve only when no finding stands. An approval is the platform's approve action, not a comment.

## Checklist

Cite the item by name in each finding.

1. **Pipeline.** CI is green on the exact head commit, and the jobs for the touched area ran (not skipped by path
   rules). Do not re-run what CI ran; read its result. A check you had to run by hand to trust the change, and that CI
   should run, is a finding: add it to CI.
2. **Claims.** The description, commit messages, and every comment and doc line added in the diff are true of the
   code. Figures and words like "only", "every", "never", "N times faster" have evidence behind them. The description
   accounts for every file in the diff and describes nothing the diff lacks.
3. **Story.** Each acceptance criterion the change claims is met as written, by behaviour a test shows. The
   `.feature` files match the plan: every criterion has a scenario that says what the criterion says, and no
   scenario adds behaviour the plan does not ask for (see `fd-build`'s executable specs). If a
   criterion changed, it changed in the requirements first (see the `fd-plan` skill), not only in the change.
4. **Hygiene.** One concern per change; unrelated changes are split out. No silent revert of an earlier fix (read the
   history of the lines touched). Renames and removals are complete everywhere: grep the old term across code, tests,
   comments and docs. Breaking changes (public API, config key, CLI flag, wire format, semantics) are declared.
5. **Tests.** New behaviour and each fixed defect have a test. Judge each by reading it: it asserts the reported
   behaviour (an assertion that would still hold with the defect present is a bad test) and reaches the call site
   where the behaviour lives, not a helper beside it. A removed or weakened test is justified in the description. No
   mutation testing and no re-running tests against altered code: that slows iteration and the pipeline, and reading
   the test answers the question.
6. **Regressions.** For every narrowed predicate, match arm or filter, name the valid cases it now excludes. For every
   deleted guard, query, check or clause, name the protection that was lost. For every changed interface, every
   caller and consumer is migrated. A function fixed twice gets its contract reviewed, not just the symptom.
7. **Design.** Flag choices with a real cost: duplication that will drift, a second source of truth, coupling across a
   real boundary, logic in the wrong layer, complexity nothing needs. The standard is the `fd-build` skill; point to
   it rather than restating it, and name the cost that will be paid.
8. **Docs.** Specs, READMEs, help text and guides affected by the behaviour change in the same change, describe the
   state after it, and agree with each other (grep the changed term). Every added or changed link resolves.
9. **Citations.** Every `file:line` you post was read at the reviewed head in this pass, never from memory or an older
   commit.
10. **Fix rounds** (re-requests). The diff since the last reviewed head touches only the findings and their tests;
    each fix has a test for the finding's scenario. New behaviour and rewrites go in their own change. Items 1 to 9
    apply to the fix diff too.

## Findings

```
**[bug|issue|question]** <item>: <summary>

Given <state>, when <action>, then <what happens> (expected: <what should>).
Impact: <who is affected and how>.
<file:line>
```

- `bug`: breaks at run time. `issue`: wrong, but will not crash (a false claim, a missing test, a costly design
  choice). `question`: you need an answer before you can judge.
- Every posted finding blocks. If it would not block, it does not get posted.
- A failing scenario is written out in full, so the author can turn it into a test.

## Summary

Post one short summary per reviewed head, author or reviewer:

```
## Review: <sha8>: APPROVED | CHANGES REQUESTED

Pipeline: <status> @ <sha8>
Findings: <n> new, <r> resolved, <s> still standing
Checks run by hand: <none | what, and the CI gap raised>
```

## Large changes

For a diff over about 50 lines or 3 files, you may fan the checklist out to parallel read-only sub-agents (for
example claims and docs; tests; regressions and design), each given the head commit, the worktree path and its items.
Re-check every finding they return against the code before posting it; drop what does not reproduce. Run items 1, 3,
4, 9 and 10 yourself.

## Keep this skill current

When the same kind of finding comes up on two changes and no checklist item covers it, or an item keeps producing
noise, change the checklist in [flying-dice/fd-review-skill](https://github.com/flying-dice/fd-review-skill), never
inside a project's submodule, then bump the submodule in the project
(`git submodule update --remote .agents/skills/fd-review`).
