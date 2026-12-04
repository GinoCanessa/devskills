---
name: dev-setup
description: "Installs or refreshes the portable `dev-*` skills, role briefs, and documentation assets in a target repository: one copy under `.agents/skills`, plus thin discovery files for each selected harness (Claude Code, Codex, Copilot CLI). USE FOR: setting up the development loop and the documentation-only `dev-explore` loop, scaffolding or auditing root `AGENTS.md`, and wiring up `scratch/`. Asks whether setup is included in or excluded from git; exclude mode uses per-skill rules in `.git/info/exclude` and leaves the shared `.gitignore` untouched. Records opt-in GitHub integration settings and the subagent model policy in the target's `AGENTS.md`. Accepts an optional target path (default: current repository) and `git_mode` of `include` or `exclude`. Idempotent and re-runnable. Never installs itself, stages, commits, or pushes."
---

# dev-setup

This is a discovery stub. The skill itself is installed once, at
`.agents/skills/dev-setup/SKILL.md`, relative to the repository root.

Read that file now and follow it exactly. Treat
`.agents/skills/dev-setup/` as this skill's own directory:
resolve every sibling skill, reference, and asset from there, never from
the directory holding this stub. If the file cannot be read, stop and
report that instead of improvising the skill.
