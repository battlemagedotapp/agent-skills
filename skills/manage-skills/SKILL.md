---
name: manage-skills
description: >-
  Use whenever the user asks to create, edit, delete, or sync a personal global
  agent skill. Keeps all personal global skills backed up in the private
  battlemagedotapp/agent-skills GitHub repo, installs them locally via npx skills,
  and reminds the user to sync other machines (such as dell-server).
---

# Manage Global Agent Skills

Personal **shared** global skills live in the private GitHub repository `battlemagedotapp/agent-skills` (SSH: `git@github.com:battlemagedotapp/agent-skills.git`), checked out locally at `/home/aman/.t3/projects/agent-skills`.

## Scope: Shared vs. Machine-Specific

- **Shared skills** (useful on every machine, e.g., laptop + `dell-server`): put in `battlemagedotapp/agent-skills` and sync via `npx skills`.
- **Machine-specific or tool-managed skills** (tied to one host's local apps, hardware, or toolchain—such as `hex*` on the laptop or locally symlinked `blood`): keep **local-only** on that machine. Do **not** add or move them into `battlemagedotapp/agent-skills` or sync them to other machines.
- If it's unclear whether a new skill should be shared or local-only, ask briefly before adding it to the repo.

## Workflow

1. **Locate or clone the repo:**
   - Work inside `/home/aman/.t3/projects/agent-skills` (if missing on this machine, clone `git@github.com:battlemagedotapp/agent-skills.git` there, and `git pull --ff-only` first if already present).
   - Never make standalone edits directly inside `~/.agents/skills/` for personal skills—always edit in `skills/<name>/SKILL.md` inside this repo so changes stay backed up in Git.

2. **Create, update, or remove the skill:**
   - Place each skill at `skills/<skill-name>/SKILL.md` with valid YAML frontmatter (`name` and `description`; add `disable-model-invocation: true` if the user only wants manual `/` invocation).
   - Keep `SKILL.md` concise, clear, and self-contained (do not cross-reference other skills), and verify a new skill's trigger does not overlap an existing skill.

3. **Commit and push to GitHub:**
   - Commit the change with a short, clear message and run `git push`.

4. **Install/sync on the current machine:**
   - Run (SSH on laptop, or HTTPS on hosts using HTTPS Git auth like `dell-server`):
     ```bash
     npx -y skills add git@github.com:battlemagedotapp/agent-skills.git -g -s '*' -a claude-code -a codex -a opencode -a antigravity -y
     ```
     *(HTTPS equivalent: `https://github.com/battlemagedotapp/agent-skills.git`)*
   - This installs into `~/.agents/skills/` (universal for Codex & OpenCode) and symlinks into `~/.claude/skills/` and `~/.gemini/config/skills/` (Antigravity).

5. **Remind the user about other machines:**
   - Always finish by giving the one-line sync command for `dell-server`:
     ```bash
     npx -y skills add https://github.com/battlemagedotapp/agent-skills.git -g -s '*' -a claude-code -a codex -a opencode -a antigravity -y
     ```
   - Offer to sync `dell-server` right away via T3 Code if they'd like.
