---
name: dev-pr-open
description: "Publishes committed work on the current branch as a pull request, in the role of a release engineer. USE FOR: explicitly pushing the branch, approving the complete PR title/body, adding one fully approved changelog-only commit when needed, and referencing bound issues. A named slot's plan commits must exactly match the captured branch work; receipt-proven publisher commits remain visible separately. With no slot, branch mode publishes the complete default-base/head range, including unmatched work. Both modes require verified non-shallow history. Accepts a full path to `plan.md` or a numeric slot. Opt-in: requires `AGENTS.md` GitHub Integration with `Enabled: yes`. The only skill permitted to push or open a PR; never force-pushes, rewrites branches, or edits slot artifacts. Changelog, push, and PR-write approvals are separate."
---

# dev-pr-open

This is a discovery stub. The skill itself is installed once, at
`.agents/skills/dev-pr-open/SKILL.md`, relative to the repository root.

Read that file now and follow it exactly. Treat
`.agents/skills/dev-pr-open/` as this skill's own directory:
resolve every sibling skill, reference, and asset from there, never from
the directory holding this stub. If the file cannot be read, stop and
report that instead of improvising the skill.
