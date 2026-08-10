# Agent Orchestration

## Available Agents

Located in `~/.claude/agents/` (or the plugin's `agents/` dir):

| Agent | Purpose | When to Use |
|-------|---------|-------------|
| tdd-guide | Test-driven development | New features, bug fixes |
| code-reviewer | Code review | After writing code |
| security-reviewer | Security analysis | Before commits, especially anything touching patient data |
| build-error-resolver | Fix build errors | When build fails or `tsc` errors appear |
| doc-updater | Documentation | Updating `PATIENT_RISK_DASHBOARD.md`, READMEs, codemaps |

Trimmed from the full `everything-claude-code` set for KardioSense. Not
included here: `planner`, `architect`, `refactor-cleaner`, `e2e-runner`
(no Playwright in this project — Vitest + RTL only). Pull these back in
from the upstream repo if the project's scope grows to need them.

## Immediate Agent Usage

- After any non-trivial code change: `code-reviewer`
- Before committing anything that touches patient name, consent, referrals,
  or the prediction payload: `security-reviewer`
- When starting a new feature or fixing a bug: `tdd-guide` (tests first)
- When `npm run build` or `tsc --noEmit` fails: `build-error-resolver`
- After finishing a feature that changes documented behavior: `doc-updater`
