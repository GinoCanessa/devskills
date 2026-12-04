---
name: dev-do
description: "Executes an implementation plan produced by `dev-plan` in the role of a staff-level Engineer. USE FOR: actually doing the work — writing/modifying code, running builds and tests, committing locally as phases complete, and keeping `plan.md` updated with current status. Accepts either a full path to the plan file or a short slot number that expands to `scratch/[MMDD]-[##]/plan.md`. Optional `max_subagents` (default 3) caps parallel sub-agent fan-out; optional `checkpoint_every` (default 0 = never) yields back to the user after every N completed phases. Adds an `Issue: #N` commit trailer when the plan binds an issue. Commits locally, but **must not push and must not open a PR** — that is `dev-pr-open`'s job. The `plan.md` file may be edited but never deleted nor committed. Pairs with `dev-request`/`dev-report` (capture the ask), `dev-plan` (author the plan), `dev-review` (review the result), `dev-issue` (publish it to GitHub), and `dev-pr-open` (push and open the PR)."
---

# dev-do

This is a discovery stub. The skill itself is installed once, at
`.agents/skills/dev-do/SKILL.md`, relative to the repository root.

Read that file now and follow it exactly. Treat
`.agents/skills/dev-do/` as this skill's own directory:
resolve every sibling skill, reference, and asset from there, never from
the directory holding this stub. If the file cannot be read, stop and
report that instead of improvising the skill.
