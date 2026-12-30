## Working on issues (AI-github-setup)

- Track work **only in GitHub issues**. The pinned backlog **#{{BACKLOG}}** is the priority list.
  Its order *is* the priority, and `Now` comes before `Next`.
- For new work, create an issue from the template (Goal / Acceptance criteria / Verification).
  Add a `P0`–`P3` label and a line in the backlog.
- **`/next [n]`** completes the next eligible issue (`.claude/skills/next/SKILL.md`).
  **`/logs`** reports on unattended batch runs.
- **Never implement `needs-decision` issues.** They wait for a human decision.
- Labels:
  - `ai-in-progress`: a session works on the issue.
  - `ai-merged`: the work is in `{{INTEGRATION}}` and waits for the push by the human.
  - `rework`: the human sent the result back with a comment. Do this work first.
  - `model:sonnet|opus`: the model that the batch runner uses.
  - `on-hold`: parked. `tracking`: epic.
- **Unattended:** `scripts/batch.py` runs `/next` again and again, with a new session for each issue.
  Start with `--dry-run`. To stop, run `touch .batch/STOP`. See `docs/ai/README.md`.
- The workflow settings (branches, check command, triage) are in `.claude/workflow.json`.

## Writing (ASD-STE100)

Write instructions, issues, commit messages, comments and reports in Simplified Technical English:

- Use a maximum of 20 words in an instruction and 25 words in a descriptive sentence.
- Give one instruction in each sentence. Put the condition first.
- Use the imperative and the active voice. Use one word for one meaning.
- Use "must" and "can". Do not use "should", "may" or "might".
- Do not remove facts or real uncertainty to make text shorter.

All rules and the relaxed level for READMEs: `docs/ai/WRITING.md`.

## Check command

CI runs `{{CHECK}}`. Run it before each merge. Never make a test weaker to get a pass.

## Git rules (`.claude/hooks/guard_git.py` enforces them)

- Work on `{{PREFIX}}<n>-<slug>` branches that start from `{{INTEGRATION}}`.
- When the check passes, merge the branch back with `--no-ff`.
- Never commit to or merge into {{PROTECTED_LIST}}.
- Never rebase `{{INTEGRATION}}`.
- Push rule: {{PUSH_RULE}}

Details: `docs/GIT_WORKFLOW.md`.
