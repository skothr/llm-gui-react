# FROZEN REPOSITORY

This repo is **frozen** — superseded by the native C++ rework **llobotomy**.
It is kept for reference and history; do not build new features here. If you
are here to change behavior, you almost certainly want the llobotomy repo
instead. Reference clarifications or small bug fixes still follow the worktree
rule below.

---

# HARD RULE: every session works in a git worktree

When two sessions share the main checkout, uncommitted work from one gets
swept into the other's `git add` and commit. Worktrees are the fix.

## Pre-flight — BEFORE your first edit/write/bash-write

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" && pwd -P)
[ "$GIT_DIR" = "$GIT_COMMON" ] && echo "MAIN CHECKOUT — MUST CREATE WORKTREE" || echo "in worktree — proceed"
```

If it says "MAIN CHECKOUT": STOP. Create a worktree at
`.claude/worktrees/<scope>/` on its own branch (via `EnterWorktree`) and work
there. Only integration commits (merge commits, or changes to `CLAUDE.md` /
`.gitignore` themselves) are permitted directly on the default branch in the
main checkout. Push the branch, open a PR (`gh pr create`), merge via PR, then
remove the worktree. `.claude/` is gitignored.

---

# What this is

A FastAPI + React/TS GUI for live LLM inspection and intervention, wrapping the
`llm-surgeon` library. `backend/` (FastAPI; imports `llm_surgeon`), `frontend/`
(Vite + React + TS; Zustand + IndexedDB; Playwright e2e in `tests/e2e`),
`docs/design-history/` (the GUI's phased design record).

# Frontend verification tiers

Run from `frontend/`. Each tier catches a strictly larger class of bug — run
what the change's risk warrants.

```bash
# Tier 1 — type check (~1s): prop/type regressions
./node_modules/.bin/tsc --noEmit
# Tier 2 — production build (~2s): module resolution, JSX transform, CSS imports
./node_modules/.bin/vite build
# Tier 3 — Playwright smoke suite (~7s headless)
npm run e2e
```

Always run Tier 3 after UI or store changes — it catches the common
React-crash-on-mount class. The smoke suite seeds state via the app's own
experiment-import (no backend required). Both `vite` and `playwright` spawn
subprocesses that touch `/dev/urandom`; run them with the sandbox disabled when
invoking via a sandboxed Bash tool.

# Running

See `README.md`. `./run.sh` boots the backend (:8000) + vite (:5173) together
with a backend-readiness probe (it blocks vite on backend HTTP readiness to
avoid Chrome's ECONNREFUSED socket-pool throttle); or run `uvicorn
backend.app:app` and `npm run dev` separately. The backend needs
`pip install -e ../llm-surgeon` first.
