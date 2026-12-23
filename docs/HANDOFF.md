# Handoff — Kill Sheet (Kirk Keel)

- **Updated:** 2026-12-23 by Antigravity
- **Open next:** `C:\Users\kirkk\Documents\projects\5kr-kill-sheet-rebrand`

## Current Goal
Rebrand the live Kill Sheet (`kill.kirkkeel.com`) from 5KR Oil to Kirk Keel without changing any calculations, and add the shared handoff protocol.

## Done
- Cloned `Greybeard00007/5kr-kill-sheet` to `C:\Users\kirkk\Documents\projects\5kr-kill-sheet` and created worktree `5kr-kill-sheet-rebrand` on branch `rebrand/kirk-keel`.
- Replaced all 5KR Oil branding (`5KR` logo -> `KK`, page title -> `Kill Sheet — Kirk Keel`, example well `Well 5KR-14H` -> `Demo Well 14H`, favicon, meta tags, print header/footer, share text, app footer, `README.md`).
- Rebuilt `src/index.html` with `scripts/build_bundle.py` and verified `node tests/test_iadc_calculations.js` (12/12 passed).
- Added `AGENTS.md`, `CLAUDE.md`, `.claude/commands/handoff.md`, `.agents/skills/handoff/SKILL.md`, and this `docs/HANDOFF.md`.

## In Progress
- **Branch:** `rebrand/kirk-keel`
- **Worktree:** `C:\Users\kirkk\Documents\projects\5kr-kill-sheet-rebrand`
- **Status:** PR open against `main` (not merged, not deployed).

## Next Steps
1. **Captain PowerShell** — Review and merge the PR on GitHub, then update the GitHub repo homepage URL:
   ```powershell
   gh repo edit Greybeard00007/5kr-kill-sheet --homepage "https://kill.kirkkeel.com"
   ```
2. **SSH'd into mastermind** — Update the static `index.html` served on port 8085 from `main` (inspect which container/directory binds port 8085 and replace `index.html` with the merged `src/index.html`).

## Open Decisions
- Whether to keep `5kr-kill-sheet` standalone or fold it into `Wells_Suite` as a module (full calculation audit is on hold until decided).

## Do Not Touch
- Do not modify `main` directly or touch mastermind without owner action.
- Do not change calculation formulas on this rebrand branch.
