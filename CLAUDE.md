# CodeAtScale — CLAUDE.md

## Project

**Name:** CodeAtScale
**Type:** Dissertation research artefact (not a production app)
**Author:** Sakshi Palve

CodeAtScale is an in-browser code execution environment built to test the hypothesis that a purely client-side, WASM-based runtime can deliver a viable interactive coding experience at scale — without a backend execution server.

## Architecture

- **Frontend:** Vite + React (this repo)
- **Execution runtime:** Pyodide (Python via WebAssembly, running entirely in the browser)
- **Multi-language support:** Planned for later phases — Pyodide first, then expand
- **No backend execution server** — all code runs client-side by design

## Current state

Minimal Vite + React scaffold. Pyodide and execution logic not yet wired in.

## Standing rules

### After every task
- Update the relevant `README.md` (or create one if it doesn't exist for that folder)
- Update this `CLAUDE.md` if the architecture, file structure, or any major decision changed
- Add a short note explaining what changed and why — these notes are dissertation evidence, not just housekeeping

### Per file and folder
For every new file or folder created, add or update a short markdown note (either a `README.md` in that folder, or a section here) explaining:
- What it does
- Why it exists
- What decision or trade-off led to creating it

### .gitignore
Maintain `.gitignore` at the repo root. It must always cover at minimum:
- `node_modules/`
- `dist/`
- `.env`
- Any Pyodide cache or downloaded WASM assets that don't belong in version control

Check and update `.gitignore` whenever a new dependency or build artefact type is introduced.

## Permissions

Claude Code may:
- Read and write any file in this repo
- Install npm packages
- Run build, lint, and test commands
- Create, rename, and delete files and folders within the project

Claude Code must not:
- Run `git push` or `git pull` — all git remote operations are done manually
- Modify git history (no force-push, rebase, or amend of published commits)

## Dissertation framing

Every architectural choice here is a research decision. When suggesting approaches, flag trade-offs explicitly — especially anything that compromises the "no backend" constraint, since that is the core hypothesis under test. Prefer the simpler implementation that keeps execution client-side over a more capable one that requires a server.
