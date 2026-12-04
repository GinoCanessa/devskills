---
name: dev-issue
description: "Publishes a slot's feature request or bug report to GitHub as an issue, with receipt-backed refresh of unchanged tool-owned content, in the role of a release-minded engineer. USE FOR: filing the GitHub issue for a slot, refreshing a proven managed request or report, attaching a finalized plan as a single managed comment, and resolving or recording the repository's GitHub integration settings. Accepts either a full path to a slot artifact or a short slot number that expands to `scratch/[MMDD]-[##]/`. Opt-in: does nothing unless the repository's `AGENTS.md` carries a `## GitHub Integration` section with `Enabled: yes`. Sole writer of GitHub issues and of the `Issue` binding row, and home of the Resolve-and-Record Protocol that `dev-pr-open` reuses. Pairs with `dev-request` / `dev-report` (author the artifact), `dev-plan` (author the plan), `dev-do` (execute it), `dev-review` (review it), and `dev-pr-open` (push and open the PR)."
---

# dev-issue

This is a discovery stub. The skill itself is installed once, at
`.agents/skills/dev-issue/SKILL.md`, relative to the repository root.

Read that file now and follow it exactly. Treat
`.agents/skills/dev-issue/` as this skill's own directory:
resolve every sibling skill, reference, and asset from there, never from
the directory holding this stub. If the file cannot be read, stop and
report that instead of improvising the skill.
