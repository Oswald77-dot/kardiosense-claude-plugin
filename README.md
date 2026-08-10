# kardiosense-claude-plugin

A trimmed-down Claude Code plugin for [KardioSense](https://github.com/Oswald77-dot/kardiosense-fork),
a cardiovascular risk screening dashboard (React + TypeScript frontend,
ML risk-prediction backend). Forked from
[WorldFlowAI/everything-claude-code](https://github.com/WorldFlowAI/everything-claude-code)
(originally by [Affaan Mustafa](https://github.com/affaan-m)) and cut down to
just what this project uses, plus a project-specific guidelines skill.

## What's kept vs. dropped

The source repo is a large general-purpose collection. This fork keeps the
pieces relevant to a React/TS frontend + API-backed ML product with real
patient data, and drops the rest.

**Skills** (`skills/`)
| Kept | Dropped | Why |
|---|---|---|
| `coding-standards` | `clickhouse-io` | No ClickHouse in the stack |
| `frontend-patterns` | `eval-harness` | Evaluates Claude coding sessions, not the risk model |
| `backend-patterns` | `continuous-learning` | Optional/low-priority, left out for now |
| `tdd-workflow` | `project-guidelines-example` | Replaced with `kardiosense-guidelines`, written for this codebase |
| `security-review` | `strategic-compact` | Low priority, small footprint, left out for now |
| `verification-loop` | | |
| `kardiosense-guidelines` (new) | | Real architecture, file structure, and patterns for this repo |

**Agents** (`agents/`)
| Kept | Dropped | Why |
|---|---|---|
| `code-reviewer` | `e2e-runner` | No Playwright in this project (Vitest + RTL) |
| `security-reviewer` | `architect` | Lower priority for current project size |
| `tdd-guide` | `planner` | Same |
| `build-error-resolver` | `refactor-cleaner` | Same |
| `doc-updater` | | |

**Commands** (`commands/`): kept the ones pairing with the agents/skills
above (`code-review`, `tdd`, `build-fix`, `verify`, `update-docs`,
`update-codemaps`, `test-coverage`, `setup-pm`). Dropped `e2e`, `eval`,
`learn`, `orchestrate`, `plan`, `refactor-clean`, `checkpoint` for the same
reasons as their paired agent/skill.

**Rules** (`rules/`): kept all of `coding-style`, `git-workflow`, `security`,
`testing`, `performance`, `patterns`. Rewrote `agents.md` to reflect the
trimmed agent list. Dropped `hooks.md` — this fork doesn't include the
hooks subsystem (see below).

**Not included:** `hooks/`, `contexts/`, `mcp-configs/`, `examples/`,
`tests/`, `scripts/` from the source repo — these are either Claude Code
CLI runtime plumbing not needed for a single project plugin, or specific to
maintaining the upstream repo itself.

If the project grows to need something that was dropped (Playwright E2E,
ClickHouse analytics, a formal eval harness for the ML model, etc.), pull it
back in from [the upstream repo](https://github.com/WorldFlowAI/everything-claude-code)
rather than reinventing it.

## Using this in kardiosense-fork

Copy (or symlink) this repo's contents into `.claude/` at the root of
`kardiosense-fork`, or install it as a Claude Code plugin pointing at this
repo — see `.claude-plugin/plugin.json`.

## Installing across projects (Claude Code CLI)

This repo has both manifests Claude Code expects:
- `.claude-plugin/plugin.json` — describes the plugin itself
- `.claude-plugin/marketplace.json` — lists it so `/plugin marketplace add` can find it

Add the marketplace, then install the plugin:

```
/plugin marketplace add Oswald77-dot/kardiosense-claude-plugin
/plugin install kardiosense-claude-plugin
```

This installs it into Claude Code's own plugin directory (not into any
project repo), so it becomes available across every project you open in
Claude Code — not just `kardiosense-fork`.

## License

MIT — see [LICENSE](LICENSE). Original work by Affaan Mustafa; KardioSense-
specific additions by Oswald-77.
