# SETUP: instructions for Claude

The user pointed you at this repository to **set up the workflow in another project**. The target
is your current repository, or the repository that the user named. Do the steps in order. Do not
make a different design, because the parts are small and fit together.

Write all project text that you create in ASD-STE100. Obey `kit/docs/ai/WRITING.md`.

## What you install

Issue-driven work with Claude Code. The human keeps control at one point (push and PR).

| Principle | Mechanism |
|---|---|
| GitHub issues with acceptance criteria define the work. One ordered list is the priority | Pinned backlog issue, labels, issue templates |
| The human controls push and PR | The agent works on `ai/<n>-<slug>` branches, merges `--no-ff` into a local branch (`ai/develop`) and never pushes |
| Tools enforce the rules that must apply | `.claude/settings.json` deny rules and the `guard_git.py` hook |
| The agent can prove its work without a human | One `scripts/check.sh` that does what CI does |
| Each task has a small, fresh context | One issue for each session (`/next`), short CLAUDE.md |
| Unattended runs continue after usage limits | `scripts/batch.py`: new `claude -p` for each issue, model triage, resume, escalation |
| No project data goes into `~/.claude` | All files are in the target repo |
| Agent text is clear and has one meaning | ASD-STE100 rules in `docs/ai/WRITING.md` |

You configure everything in `.claude/workflow.json` of the target. `bootstrap.py` does the
mechanical work. You do the project work (steps 2 and 4).

## Step 0: Get the kit and prepare the target

```bash
git clone --depth 1 <kit-url> "$TMPDIR/AI-github-setup"   # or use the checkout you were given
cd <target repository>                                       # must be a git repo with a GitHub origin
git status --short                                            # work on a clean tree; else tell the human
gh auth status                                                # needed for labels + backlog issue
```

If the target has uncommitted changes, stop and ask. Do the setup on a branch
(`git switch -c ai/claude-setup`), never directly on `main`, `master` or `develop`. **Never push.**
The human pushes, unless the human told you differently.

## Step 1: Ask the human (only what you cannot find)

First read the repo (CI configuration, README, package files, branches). Then ask all questions in
**one** message. Give a proposed answer for each question, so that the human can reply "yes".

1. **Check command:** what does CI run (lint, build, tests)? Propose it from the CI configuration.
2. **Base branch:** where do the PRs of the human go (`main`, `develop`)? Propose the default branch.
3. **Push policy:** can the agent push? The default is **no**. The human pushes `ai/develop` and
   opens the PR.
4. **High-risk areas** that need explicit approval (payments, authentication, production data,
   migrations). Make them hard rules in CLAUDE.md and "needs approval" marks in the backlog.
5. **Backlog:** is there a pinned backlog issue? If not, the installer creates one.
6. **Language** for documents and issues. The default is the language of the repo.

Use the defaults for all other settings. Do not ask about branch names or labels.

## Step 2: Install

```bash
python3 <kit>/bootstrap.py --target . --dry-run --create-labels --create-backlog   # look first
python3 <kit>/bootstrap.py --target . --create-labels --create-backlog \
    [--base main] [--check-cmd "npm test" ...] [--description "one line about the project"] \
    [--allow-push] [--kit-url <url you cloned from>]
```

You can run the installer again. It never overwrites project files. Later, use `--update` to
refresh the files that the kit owns. The installer does these tasks:

- It copies hooks, skills, scripts, issue templates, the workflow and documents.
- It writes `.claude/workflow.json` and **merges** into `.claude/settings.json`.
- It adds a managed block to `CLAUDE.md` and adds `.batch/` to `.gitignore`.
- It writes a first `scripts/check.sh` from the tools that it detects.
- It creates the labels and the pinned backlog issue, and records the issue number.

## Step 3: Make `scripts/check.sh` real

The generated script is a guess. Replace it with **exactly what CI runs**. Then a local pass means
a CI pass. Read `.github/workflows/*` and use the tool versions of CI. The script must:

- run from a clean checkout without secrets or a personal `.env`;
- accept optional test selectors in `"$@"`;
- remove its temporary data (containers, temporary databases);
- exit with a non-zero code on each failure.

Run the script and record the baseline. If tests fail *before* your changes, write the known
failures into CLAUDE.md. A failing baseline costs time in each later run. Tell the human and
recommend that they correct it first.

In `.claude/workflow.json`, set these keys:

- `format`: a formatter command for each file extension. Use formatting only, never lint autofix.
- `project_description`: one or two sentences. Model triage uses them.
- `triage.opus_title_regex`: words that show high risk in *this* project, for example
  `migrations?|payments?|auth`.

## Step 4: CLAUDE.md and the backlog

- Complete `CLAUDE.md` above the managed block. Include:
  - one paragraph about the project, with the differences between host and runtime;
  - the commands;
  - the numbered **hard rules**, with the high-risk areas from step 1;
  - the problems that are not obvious.
- For each line, ask: "Without this line, does the agent make mistakes?" Keep 60 to 80 lines. Put
  long reference text in `docs/ai/` and link to it.
- If the project uses other agents (Cursor, Codex), add an `AGENTS.md` that only **points** to
  CLAUDE.md. Never copy rules, because copies become different.
- Put the first issues into the backlog (`gh issue edit <n> --body-file …`), one line each, in
  order: `- [ ] #12 Title`.
- Check each issue against the templates. Unattended work needs Goal, Acceptance criteria and
  Verification.
- Do not write project data into `~/.claude/`.

## Step 5: Verify, in this order

```bash
python3 .claude/hooks/test_guard_git.py          # 21/21 passed
scripts/check.sh                                  # green, or exactly the recorded baseline
scripts/batch.py --dry-run --max-issues 5         # picks + model reasons look sane
# headless smoke test: must report status "none", no permission denials, no branch/label changes
claude -p "/next 999999 --batch sonnet" --model haiku --permission-mode auto --max-turns 15 \
  --no-session-persistence --output-format json \
  --json-schema '{"type":"object","properties":{"status":{"type":"string"},"issue":{"type":["integer","null"]},"summary":{"type":"string"}},"required":["status","issue","summary"]}'
```

After the smoke test, examine `git branch` and the labels. Undo all changes that the test made.
Then start a first real run while the human watches: `scripts/batch.py --max-issues 1`.

## Step 6: Hand over

Commit the setup on its branch (`chore: set up AI-github-setup`) in logical commits. **Do not** push
or merge. Tell the human, briefly:

- what you installed and what you changed (check command, hard rules, format, triage);
- the verification evidence (number of guard tests, check result, dry-run output);
- what they must do: run `git push -u origin <branch>` and open the PR;
- what is optional: protect the base branch and require the CI checks;
- how to use it: `docs/ai/README.md` (`/next`, `scripts/run-batch.sh`, `/logs`).

## Update an existing installation

`workflow.json` has a `kit` entry. To update, clone the kit again and run
`python3 <kit>/bootstrap.py --target . --update`. The command refreshes hooks, skills, scripts and
`docs/ai/WRITING.md`. It merges new keys into the settings, the CLAUDE.md block and the
configuration. It does not change the files that the project owns. Examine the diff.

## Problems that we had

| Problem | Solution |
|---|---|
| A global `/issue` skill pushed and merged to `main` against the repo rules | Put the skills into the repo. Never depend on global workflow skills |
| Rules were in some documents, not enforced, and partly in conflict | One source (CLAUDE.md), hooks for hard rules, delete old documents |
| A git guard matched "git push" in the text of a comment or commit message | `guard_git.py` examines only shell segments that run git. Keep the self-test |
| A format hook with lint autofix deleted new imports | Only format on edit. Run the full lint in the check command |
| Each session installed the linter again or made its own test database | One `scripts/check.sh` with fixed versions that needs nothing else |
| `claude -p` in auto mode denied `gh issue edit` and chained git commands | Explicit allow rules. One command in each Bash call |
| A weak model used a different issue for a number that did not exist | Skill rule: an explicit number wins, else status `none`. Run the smoke test |
| Triage sent all issues to Opus | Rules use only title and labels, Haiku does the other issues, escalation finds errors |
| `Closes #n` did not close issues merged into a non-default branch | The `ai-merged` label and `close-merged-issues.yml` |
| An old `gh` from the distribution made `gh issue view` fail | Install `gh` from the apt repository of GitHub |
| A usage limit in `-p` mode ends the run | Commit early (the skill says this). `batch.py` waits for the reset and resumes |
