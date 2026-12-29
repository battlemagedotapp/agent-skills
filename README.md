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

- `adversarial-review` — Proportional, independent, multi-perspective adversarial review of plans, diagnoses, and implementations.
- `demo-video` — Clean, human-paced product/gameplay walkthrough recordings isolated from production code with frame-by-frame self-QA.
- `diagnose-repo` — Read-only deterministic repo/layer audit for vibe-coded tech debt, layers fighting each other, verification waste, and 10x–100x wins.
- `diagnose-thread` — Read-only active thread inspection for real progress, realistic ETA, hidden wall-clock bottlenecks, shortcuts, and latest visuals.
- `handoff` — Turn a side-chat or planning discussion into one lean, copy-paste-ready message for the main or fresh thread.
- `manage-skills` — Workflow for creating, editing, pushing, and syncing global skills in this repo.
- `paraphrase` — Clean up a rough/voice-dictated prompt using thread context (user-invoked only).
- `rearchitect` — Aggressive top-down layer or repo re-architecture from product value with zero backwards compatibility and deterministic coverage.
- `refine` — Paraphrase a prompt plus brief recommendations and an optional suggested version (user-invoked only).
- `repo-bootstrap` — Clean new-repository setup (read-only alignment, shallow `_refs/` outside git, GitHub, T3 Code, lean docs, kickoff prompt).
- `share-deliverable` — External human-facing messages and clean bilingual JA/EN PDFs and offline HTML guides free of AI fluff.
- `system-sweep` — Read-only host disk, RAM/tmpfs, user-app, and Git worktree/branch/T3 thread audit with a tiered risk menu.
- `ui-craft` — Design-system-first UI implementation standard (tokens, shared primitives, first-class forms/overlays, chrome stability, EN/JA resilience).
- `ux-audit` — Worst-case interactive UI stress-testing (EN/JA only, async chaos, zoomed-in pixel checks, desktop/mobile) without repo-level seeding.
- `visual-explain` — Intuitive step-by-step explanations with uncluttered still HTML/SVG flow diagrams and real computed 2D/3D math plots.
- `writing-for-agents` — Keep `AGENTS.md`, `CLAUDE.md`, and `SKILL.md` files short, concrete, pointer-driven, and free of no-ops.
