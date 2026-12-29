---
name: repo-bootstrap
description: >-
  Initialize a brand-new repository cleanly: read-only alignment, shallow
  upstream references outside git, local repo, private GitHub repo, T3 Code
  project registration, lean AGENTS.md and docs, and a clean kickoff message.
  ONLY invoke when the user uses /repo-bootstrap or explicitly asks to create,
  initialize, or bootstrap a new project/repository — never auto-invoke inside
  an existing repo.
---

# Repo Bootstrap

Set up a brand-new repository with clean structure, isolated upstream references, private GitHub hosting, T3 Code registration, and lean docs—ready for implementation in a fresh thread.

## Rules
1. **Align read-only first:** Before creating directories, repos, or files, confirm the project name, local directory, stack, and approved upstream references (unless the user already gave explicit go-ahead for all of them).
2. **Place code and user data cleanly:**
   - Create the repository in the directory the user specifies (typically `~/lab/<name>` for lab libraries/engines or `~/.t3/projects/<name>` for standalone apps).
   - If the app stores persistent personal user data (e.g., local databases or user files), keep that data outside the git repo (such as `~/Documents/<App>/`) so cleanups never delete user data.
3. **Stage upstream references outside git:**
   - Shallow-clone (`--depth 1`) approved upstream open-source references into a shared read-only references folder outside the repo (such as `~/lab/_refs/<name>`). Never vendor reference repos into git.
   - Document each reference's URL, local path, and role in `docs/references.md`.
   - **Reference quarantine:** Do not pull the user's older or low-quality personal repositories in as implementation references unless the user explicitly asks.
4. **Provision Git, GitHub, and T3 Code:**
   - Initialize the repo on `main` with a clean initial commit.
   - Create a **private** GitHub repository under `battlemagedotapp/<name>` (unless the user specifies another org or visibility) and push `main`.
   - Register the repository as a T3 Code project and attach any tracked `_refs` folders and useful quick scripts.
5. **Write short, pointer-driven docs:**
   - Keep `AGENTS.md` short and pointer-driven: state core invariants and point to `docs/` rather than stuffing tutorials or copied docs inline.
   - Create only the focused docs the project actually needs (e.g., `README.md`, `docs/vision.md`, `docs/architecture.md`, `docs/references.md`).
6. **Verify prerequisites, then stop before full implementation:**
   - Run a minimal smoke/prerequisite check (e.g., toolchain builds or empty test passes) unless the user asked for full implementation in this same thread.
   - Finish by giving a concise, copy-paste-ready kickoff prompt (pointing to `AGENTS.md`, `docs/`, and `_refs/` by path rather than pasting docs inline) inside one plain ` ```text ` block so the user can launch the main build thread cleanly.
