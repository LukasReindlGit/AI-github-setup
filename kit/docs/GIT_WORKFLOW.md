# Git workflow for agents

## Branches

- **{{PROTECTED_LIST}}:** the branches of the humans. Changes go there **only through humans**
  (review and merge).
- **`{{INTEGRATION}}`:** the integration branch of the agent. All completed agent work collects
  here. The human takes all of it with **one** PR `{{INTEGRATION}}` → `{{BASE}}`.
- **Topic branches:** `{{PREFIX}}<issue>-<slug>`, for example `{{PREFIX}}42-login-rate-limit`.
  Start each one from `{{INTEGRATION}}`, with one issue for each branch. A later run uses the number
  to find and resume it.
- Human feature branches: the names that the team uses.

## Hard limits for the agent

The agent must **not**:

- commit or merge **on** a protected branch, or prepare a merge into one;
- {{PUSH_BULLET}};
- rebase, reset --hard or force on `{{INTEGRATION}}` (it grows only by merges);
- skip git hooks (`--no-verify`).

Claude Code enforces these limits. `.claude/settings.json` denies `git push` (unless `allow_push`
is set). `.claude/hooks/guard_git.py` blocks the other actions. Other agents have no technical
guard. For them, use discipline and branch protection on the remote.

## Agent flow

1. Run `git status`. Make sure that there are no unexpected changes.
2. Keep `{{INTEGRATION}}` current:
   - If it is missing, run `git switch -c {{INTEGRATION}} {{BASE}}`.
   - If the human merged into `{{BASE}}`, run `git switch {{INTEGRATION}} && git merge {{BASE}}`.
     Do not rebase.
3. Create the topic branch: `git switch -c {{PREFIX}}<n>-<slug> {{INTEGRATION}}`.
4. Work and commit in logical units. Write `Closes #<n>` in the commit that completes an issue.
5. When the check passes, run `git switch {{INTEGRATION}} && git merge --no-ff {{PREFIX}}<n>-<slug>`.
   The merge message names the issue:
   `Merge branch '{{PREFIX}}<n>-<slug>' into {{INTEGRATION}} (#<n>)`.
6. Give the human the push command and the list of completed issues. Keep unfinished work on its
   topic branch. **Do not** merge it.

## Human: taking over

1. Run `git push -u origin {{INTEGRATION}}`.
2. Open and merge the PR `{{INTEGRATION}}` → `{{BASE}}`. Then the workflow `close-merged-issues.yml`
   closes the open `ai-merged` issues whose merge commit is on `{{BASE}}`. It does not close
   `rework` issues. `Closes #n` alone works only on the default branch of the repository.
3. At its next start, the agent merges `{{BASE}}` back into `{{INTEGRATION}}`.

Recommended on GitHub: protect {{PROTECTED_LIST}} with a branch rule that requires your CI checks.
