---
name: manage-skills
description: >-
  Use whenever the user asks to create, edit, delete, or sync a personal global
  agent skill. Keeps all personal global skills backed up in the private
  battlemagedotapp/agent-skills GitHub repo, installs them locally via npx skills,
  and reminds the user to sync other machines (such as dell-server).
---

# Manage Global Agent Skills

Personal global skills live in the private GitHub repository `battlemagedotapp/agent-skills` (SSH: `git@github.com:battlemagedotapp/agent-skills.git`), checked out locally at `/home/aman/.t3/projects/agent-skills`.

## Workflow

1. **Locate or clone the repo:**
   - Work inside `/home/aman/.t3/projects/agent-skills` (if missing on this machine, clone `git@github.com:battlemagedotapp/agent-skills.git` there, and `git pull --ff-only` first if already present).
   - Never make standalone edits directly inside `~/.agents/skills/` for personal skills—always edit in `skills/<name>/SKILL.md` inside this repo so changes stay backed up in Git.

2. **Create, update, or remove the skill:**
   - Place each skill at `skills/<skill-name>/SKILL.md` with valid YAML frontmatter (`name` and `description`; add `disable-model-invocation: true` if the user only wants manual `/` invocation).
   - Keep `SKILL.md` concise and clear.

3. **Commit and push to GitHub:**
   - Commit the change with a short, clear message and run `git push`.

4. **Install/sync on the current machine:**
   - Run:
     ```bash
     npx -y skills add git@github.com:battlemagedotapp/agent-skills.git -g -s '*' -y
     ```
   - Ensure Antigravity (`~/.gemini/config/skills/`) also has symlinks to `~/.agents/skills/<name>` if `npx skills` didn't link that directory.

5. **Remind the user about other machines:**
   - Always finish by giving the one-line sync command for other machines (e.g., `dell-server`):
     ```bash
     npx -y skills add git@github.com:battlemagedotapp/agent-skills.git -g -s '*' -y
     ```
   - Offer to sync `dell-server` right away if they'd like.
