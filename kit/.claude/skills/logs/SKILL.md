---
name: logs
description: Give a short read-only report of batch runs (runs, results, open items). Do nothing else.
disable-model-invocation: true
allowed-tools: Bash(scripts/batch-report.sh*)
---

# /logs: batch report

Snapshot (collected by `scripts/batch-report.sh`, read-only):

!`scripts/batch-report.sh 30`

## Your task

Change the snapshot above into a **short report** and stop. This task is strictly read-only.
**Do not** run a different command, read other files, correct problems, change labels or commit.
Do not start follow-up work. If something looks wrong, *say so* in one line. The human decides.

If the snapshot above is missing, the command did not run. Then run `scripts/batch-report.sh 30`
one time and use its output. You can run only that command.

Use this format, with approximately 15 lines at most. Use the writing rules in `docs/ai/WRITING.md`.

1. **Status:** batch running, finished or stopped, with the time. If the log gives a reason for a
   stop, include it.
2. **Results:** one line for each run: `#n title: model, status, minutes, $cost`. Mark `blocked`,
   `escalated`, `limit`, `crash` and `max_turns` clearly.
3. **Needs you:**
   - `needs-decision` issues;
   - stuck `ai-in-progress` or open `rework` issues (only while no batch runs);
   - a dirty tree or the wrong branch;
   - the STOP file;
   - open `[auto] Batch stopped:` issues.
4. **Waiting for your push:** the number of unpushed merges on `{{INTEGRATION}}` and the issues that
   they close. If there are unpushed merges, end with `git push -u origin {{INTEGRATION}}`.
