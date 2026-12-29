# agent-skills

Personal global agent skills backed up on GitHub and installed via `npx skills`.

## Install / Sync on any machine

```bash
# SSH (e.g., laptop)
npx -y skills add git@github.com:battlemagedotapp/agent-skills.git -g -s '*' -a claude-code -a codex -a opencode -a antigravity -y

# HTTPS (e.g., dell-server)
npx -y skills add https://github.com/battlemagedotapp/agent-skills.git -g -s '*' -a claude-code -a codex -a opencode -a antigravity -y
```

To update already-installed skills and discover newly added ones:

```bash
npx -y skills update -g --discover -y
```

## Skills

- `paraphrase` — Clean up a rough/voice-dictated prompt using thread context (user-invoked only).
- `refine` — Paraphrase a prompt plus brief recommendations and an optional suggested version (user-invoked only).
- `manage-skills` — Workflow for creating, editing, pushing, and syncing global skills in this repo.
