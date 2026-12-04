---
name: dev-complete
description: "Orchestrates the local inner loop from a request or report to local commits with read-only readiness and scope-based routing. USE FOR: running or resuming intake -> optional approach contest -> plan -> execution, then independent review and remediation. Accepts a slot or full slot-directory path, kind `request` or `report`, content, and optional `mode`, `max_subagents` (default 3, concurrency only), and `review_iterations` (default 1, ceiling; 0 skips review). `automatic` answers questions as recorded assumptions; `interactive` relays justified questions and confirmations. Reuses valid unchanged artifacts and resumes known owners instead of duplicating stages. Owns no artifact. Commits locally only; never pushes, opens a PR, or writes to GitHub. Publishing stays user-initiated via `dev-issue` / `dev-pr-open`."
---

# dev-complete

This is a discovery stub. The skill itself is installed once, at
`.agents/skills/dev-complete/SKILL.md`, relative to the repository root.

Read that file now and follow it exactly. Treat
`.agents/skills/dev-complete/` as this skill's own directory:
resolve every sibling skill, reference, and asset from there, never from
the directory holding this stub. If the file cannot be read, stop and
report that instead of improvising the skill.
