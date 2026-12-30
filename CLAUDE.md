# AI-github-setup

This template kit installs an issue-driven Claude Code workflow into other repositories.

- **If the user gave you the URL of this repo to set up *their* project, read `SETUP.md` and obey it.**
  Do not change the files of this repo for that task. They are not the target project.
- To work *on* the kit, know these parts:
  - `kit/` holds the installed files with `{{TOKENS}}`. `bootstrap.py` renders them.
  - `bootstrap.py` is the installer.
  - `SETUP.md` is the procedure for agents.
- After a change, run `python3 -m unittest discover -s tests`.
- Do not refer to real projects, people or hosts in the kit. Put project settings in `workflow.json`.
- If a rule must always apply, make it a hook, not a sentence.
- Keep `kit/` and `SETUP.md` in agreement.
- Write all agent instructions in ASD-STE100. Obey `kit/docs/ai/WRITING.md`.
