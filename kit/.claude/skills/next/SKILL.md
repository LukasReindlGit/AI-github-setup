---
name: next
description: Take the next backlog issue (or the given issue number). Complete it on a topic branch and merge it into the integration branch. Never push.
argument-hint: "[issue-number] [--batch sonnet|opus]"
disable-model-invocation: true
---

# /next: work one backlog issue

Do one issue in each run, then stop. The human pushes `{{INTEGRATION}}` and opens the PR.
Your work ends with a `--no-ff` merge into the local `{{INTEGRATION}}` and a comment on the issue.

- Git rules (`.claude/hooks/guard_git.py` enforces them): `docs/GIT_WORKFLOW.md`.
- Project settings (branches, check command, backlog number): `.claude/workflow.json`.
- Writing rules for commits, comments and reports (ASD-STE100): `docs/ai/WRITING.md`.

Arguments: `$ARGUMENTS`

`--batch <model>` means that `scripts/batch.py` started you unattended on that model. No person
watches the run. Never wait for input. Obey the escalation rules in step 4. **Always** finish as
step 6 tells you.

Run git and gh commands **one in each Bash call**. Do not chain them with `&&`, `||`, loops or
subshells. The permission allowlist matches single commands. It can deny compound commands in
unattended runs.

Create and change files **only with the Edit and Write tools**. Do not use Bash scripts for this
(`python - <<EOF`, `sed -i`, `perl -i`, `cat > file <<EOF`). The auto-mode classifier can deny
those scripts, and then an unattended run ends as `failed`. For a large change, make some smaller
Edit calls. You can run formatters.

**Skip rules.** Do not work on an issue if one of these conditions is true:

- The issue is closed or assigned.
- It has the label `needs-decision`, `on-hold`, `tracking` or `ai-merged`.
- The backlog or the issue says that it needs human approval (see the hard rules in CLAUDE.md).
- It needs access that you do not have (servers, production).

**Rework.** The `rework` label means that a human rejected the earlier AI result. The human left a
comment that says what to change.

- Do rework issues **before** all backlog items.
- The label `ai-merged` does **not** exclude a rework issue. The other skip rules still apply.
- The task is the newest human comment or comments after the last AI result comment.
- Compare these comments with the original acceptance criteria. Do not redo correct work.
- The rework is complete when you merged it and removed the `rework` label (step 5).

## 1. Pick the issue

**A. The arguments contain an issue number** (this is always true with `--batch`):
work on **exactly** that issue. Never look at a different issue. Run
`gh issue view <n> --json number,title,body,labels,assignees,state,comments`.

- If the issue does not exist or the skip rules exclude it, finish with status `none`. Give the
  reason. Never use a different issue as a replacement.
- The issue can have the label `ai-in-progress` and an unmerged branch
  (`git branch --no-merged {{INTEGRATION}} --list '{{PREFIX}}<n>-*'`). Then you resume work that a
  usage limit or a crash stopped. Read `git log {{INTEGRATION}}..<branch>` and the comments.
- Do not resume a branch that is already merged into `{{INTEGRATION}}`. It is history, for example
  the work that a `rework` sent back.

**B. No issue number** (interactive):

1. First, resume an open `ai-in-progress` issue that has an unmerged `{{PREFIX}}<n>-*` branch.
2. Then do rework. Run `gh issue list --label rework --state open`. Use the backlog order, with
   unlisted issues last. Take the first issue that the skip rules do not exclude.
3. If there is none, run `gh issue view {{BACKLOG}}`. Read the unchecked items in **Now**, then in
   **Next**, from top to bottom. Take the first item that is eligible and not `ai-in-progress`.
4. If no issue qualifies, report each skipped issue and its reason. Finish with status `none`.

If the issue is not claimed, claim it: `gh issue edit <n> --add-label ai-in-progress`.

## 2. Prepare

```bash
git status
git switch {{INTEGRATION}}
git fetch -q origin
git merge origin/{{BASE}}                        # only if it's ahead; never rebase
git switch -c {{PREFIX}}<n>-<short-slug> {{INTEGRATION}}   # or switch to the existing unmerged {{PREFIX}}<n>-* branch
```

If `{{INTEGRATION}}` does not exist, run `git switch -c {{INTEGRATION}} {{BASE}}`.

For a rework, start a new branch `{{PREFIX}}<n>-rework-<short-slug>` from `{{INTEGRATION}}`. The old
branch is already merged.

Uncommitted changes are permitted only when you resume the branch of the same issue. They are your
own work, so examine them and continue. For all other uncommitted changes, stop with status
`failed`.

Read the issue body **and all comments**. The answers to earlier questions are in the comments.
Read the pointers in CLAUDE.md (context, file map, hand-off notes) that apply to this issue.

**Blocked?** Stop if the issue is ambiguous and the answer changes behaviour, UX, data model or
security. A large issue is *not* a reason to stop. To stop:

1. Post numbered questions with `gh issue comment <n> --body-file <file>`.
2. Change the labels: `--remove-label ai-in-progress --add-label needs-decision`. Keep `rework`.
   Then the issue comes back first after the decision.
3. Commit partial work on the topic branch. **Do not** merge it.
4. Finish with status `blocked`.

## 3. Implement

- If the change touches some files or the method is not obvious, make a plan first.
- Make the smallest change that meets all acceptance criteria. Obey the existing patterns.
- Write tests for new logic. Put them where the existing tests are (see CLAUDE.md).
- Commit in logical units, early and often. An interrupted run resumes from your commits.
- Write `Closes #<n>` in the commit that completes the issue.

## 4. Verify

```bash
{{CHECK}}                 # the CI mirror: lint, build, tests
```

A foreground Bash call can last 10 minutes at most. If the check takes longer, run it with
`run_in_background: true` and write the output to a log file. Then read the log in foreground
calls. Do not pipe a long run through `tail`, because you lose the result.

```bash
{{CHECK}} > .batch/check-<n>.log 2>&1; echo "check exit=$?" >> .batch/check-<n>.log   # run_in_background
timeout 570 bash -c 'until grep -q "^check exit=" .batch/check-<n>.log; do sleep 15; done'; tail -30 .batch/check-<n>.log
```

Correct each failure that does not also occur on `{{INTEGRATION}}`. If you are not sure, run the
same check on `{{INTEGRATION}}` and compare. Never weaken or delete a test to get a pass.

**Escalation (batch mode).** Do this if your failures remain after three fix-and-rerun cycles.

- On **sonnet**:
  1. Commit the work in progress (`wip(#<n>): …`).
  2. Comment on the issue: what fails and what you tried.
  3. Change the labels: `--remove-label model:sonnet --add-label model:opus`. Keep `ai-in-progress`.
  4. Finish with status `escalated`. An Opus run resumes from your branch.
- On **opus**:
  1. Commit the work in progress.
  2. Post numbered questions or findings on the issue.
  3. Replace `ai-in-progress` with `needs-decision`.
  4. Finish with status `blocked`.

When the check passes, get a review with a fresh context. Use a subagent (model: sonnet). It
reviews `git diff {{INTEGRATION}}...HEAD` against the acceptance criteria of the issue. Ask it only
for correctness bugs and unmet criteria, not for style.

Run the subagent in the **foreground**. Wait for its report before you integrate or write your
final message. If a background subagent reports after your final result, the batch runner gets no
structured status. Correct the real findings and run the check again.

## 5. Integrate

```bash
git switch {{INTEGRATION}}
git merge --no-ff {{PREFIX}}<n>-<short-slug> -m "Merge branch '{{PREFIX}}<n>-<short-slug>' into {{INTEGRATION}} (#<n>)"
gh issue edit <n> --remove-label ai-in-progress --add-label ai-merged
gh issue edit <n> --remove-label rework             # rework only, and only once it's merged
```

Comment on the issue. For a rework, answer each point of the rework comment. Include:

- what changed (files and behaviour);
- how you verified it (check result);
- what is still open;
- the follow-up work, which you must file as new issues.

## 6. Finish

Do this before your final message, for all status values:

- Be on `{{INTEGRATION}}` with a clean working tree (`git status --porcelain` is empty).
- Keep unfinished work committed on its `{{PREFIX}}<n>-*` branch.

If a denied command or a similar problem prevents this, the batch runner commits the remaining
changes as `wip(#<n>): …` on the issue branch. The next run resumes them.

Write a short final message:

- status: `merged` | `blocked` | `escalated` | `none` | `failed`
- issue, branch, merge commit
- verification evidence (test counts, lint result)
- in interactive mode: `git push -u origin {{INTEGRATION}}`
- open questions or follow-up issues, if there are any
