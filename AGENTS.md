# Codex Instructions

This is the Codex boundary for repositories using the AI Operating System starter. Claude Code keeps using `CLAUDE.md` and `.claude/` unchanged.

## Defaults

- Read `.agents/skills/caveman/SKILL.md` before the first reply and follow it, without asking or requiring `$caveman`. In short: cut whole sentences that add nothing, keep normal grammar in the rest, and make the last message of a job stand alone. Keep code, commands, identifiers, errors, commits, PR text, and files written for human readers normal.
- Use plain prose for security warnings, irreversible confirmations, and ambiguous multi-step decisions, then resume caveman. A new session restores caveman after the user temporarily disables it.
- Read only `CLAUDE.md`'s Verification and Environment & Deploy Target sections for configured project facts. Use `.claude/reference/` for architecture, commands, deployment, and pitfalls. Other `CLAUDE.md` workflow rules are not Codex instructions.
- Never execute `.claude/hooks/session-start.sh` in Codex.
- No unit tests or type tests unless the user asks.

## Capabilities

- Inspect tools exposed in the current session before using subagents, browser control, connectors, or interactive input. Config flags alone are not proof.
- All sessions and subagents on the same Playwright major.minor version share one test Chrome: `connectSharedChrome()` from `scripts/lib/shared-browser.mjs` (needs `playwright` or `playwright-core` installed). Each parallel job uses its own `browser.newContext()`, never a tab in someone else's, and ends with `browser.close()`, which leaves Chrome running for the others. Launch a separate one through `launchPlacedChrome()` (`scripts/lib/launch-chrome.mjs`) only for frame-timing or performance measurements, heavy 3D, video export, special launch flags or a debugging port, a visible window, a persistent profile or extension, or crash and memory tests. The `playwright-iso` MCP server from `.mcp.json` (`@playwright/mcp --isolated`) is one browser per session, shared by every agent that uses it (`--isolated` only keeps the profile in memory): use it from one agent at a time. Never the official playwright plugin: it holds one persistent profile, and a second connection fails with "Browser is already in use ... use --isolated" and deadlocks.
- Spawn subagents with fresh context (`fork_turns: "none"`) and a self-contained brief by default. Inherit conversation history only when the task specifically benefits from it. Independent reviewers always start fresh; report a capability gap if the exposed runtime cannot provide this.
- For local web UI testing in Codex, use the in-app Codex Browser first. Use standalone Playwright only when Codex Browser cannot perform a necessary check or the user explicitly requests Playwright. This rule is Codex-only and does not change Claude Code's verification workflow.
- Serial fallback is valid only when independence is not part of the deliverable. `impartial-review`, `advocate`, and `why` require fresh independent context; if unavailable, report the gap.
- Claude `Workflow` programs are not Codex programs. Recreate their intent with exposed Codex agents or flag them blocked.
- Keep critical Codex rules here rather than in project hooks, which require separate trust and can be disabled.

## RTK

- When installed, prefer `rtk` for noisy supported reads: `rtk git status`, `rtk git diff`, `rtk git log`, `rtk git show`, `rtk rg`, and `rtk read`.
- Use `rtk test <command>` for failure-focused output; preserve its exit code and rerun natively when full success output is required as evidence.
- Use native commands for mutations, interactivity, unsupported syntax, exact-output parsing, and diagnosis when filtering hides detail.
- Codex has no Claude RTK rewrite hook here. Invoke `rtk` explicitly.

## Gates under a review sandbox

- The gates are `npm run typecheck`, `npm run lint`, and `npm test` (`test:mjs` for the node suites, `test:ts` for the TypeScript ones, both from `node_modules`, no network fetch).
- `codex exec review` runs workspace-write over the workdir and temp only. Anything writing outside that fails there, `npm` and `npx` first, because their cache is under `%LOCALAPPDATA%` or `~/.npm`. A gate that comes back as a permission error under review is an artefact of the sandbox, not a defect in the diff: read the gate results stated in the request instead.
- Repo-wide `npm run lint` carries pre-existing `@next/next/no-html-link-for-pages` and `no-img-element` errors in the threadline, showcase, morrow and prediction-lab prototypes. They predate any current branch; scope lint findings to the files the diff touches.

## Safety

- Caveman is a communication default, not side-effect authorization. Auto-merge and other persistent side-effect modes require explicit current-session intent.
- Do not inherit Claude auto-commit, push, PR, or merge. Ship only when the request includes shipping.
- Never push to `main`, force-push, merge, delete branches/worktrees, migrate, deploy, install runtime dependencies, or modify external checkouts without explicit approval.
- Stage explicit paths, preserve unrelated changes, and verify before claiming completion.

## Shared Assets

- `.claude/skills/` remains Claude’s library. Codex uses standalone native skills under `.agents/skills/`, registered in `.agents/skill-modes.json` as `native` or `disabled` (Claude-only). Read them directly and resolve resources from their Codex skill directory.
- Read relevant `.claude/reference/` material before unfamiliar work and `.agents/CODEX-SKILL-COMPATIBILITY.md` before adapted, gated, or dangerous skills.
- Adding or editing a skill updates its standalone Codex version in the same change and registers it `native` (or `disabled`) in `.agents/skill-modes.json`; never ship a generated adapter. For a `native` skill, once its port matches, run `node .claude/scripts/sync-codex-skills.mjs --baseline <name>` (`disabled` skills skip it), then `--check`; CI fails on drift or a missing registration. Use `addskill` for create/import/update/install; it uses built-in `skill-creator` for Codex authoring.
- Tool mapping: `.agents/codex-tools.md`.

## Starter Maintenance

Only in the canonical `claude-starter` template repository: keep `bootstrap/` PowerShell 5.1 files ASCII-only and shell scripts LF. Claude gets its hooks and slash skills; Codex gets `AGENTS.md` and `.agents/skills/`. Keep private paths, tokens, and maintainer-only workflow out of defaults.
