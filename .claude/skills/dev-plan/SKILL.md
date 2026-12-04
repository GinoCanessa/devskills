---
name: dev-plan
description: "Builds and iterates on a detailed implementation plan in the role of a staff-level Engineering Lead, working from either a `featurerequest.md` (from `dev-request`) or a `bugreport.md` (from `dev-report`). USE FOR: turning a bug report or feature request into a phased, reviewable `plan.md`; refining or answering questions on an existing plan. Accepts either a full path to the source file or a short slot number that expands to `scratch/[MMDD]-[##]/` and auto-discovers the source there. Plans from a sibling `approach.md` when the slot holds one, and otherwise offers `dev-approach` once before falling back to planning straight from the source. The source request and every approach artifact are read-only. Plan output is written to `plan.md` in the same directory. Pairs with `dev-approach` (decide the shape first), `dev-do` (execute the plan), `dev-review` (review the result), `dev-issue` (publish the plan to its GitHub issue), and `dev-pr-open` (push and open the PR)."
---

# dev-plan

This is a discovery stub. The skill itself is installed once, at
`.agents/skills/dev-plan/SKILL.md`, relative to the repository root.

Read that file now and follow it exactly. Treat
`.agents/skills/dev-plan/` as this skill's own directory:
resolve every sibling skill, reference, and asset from there, never from
the directory holding this stub. If the file cannot be read, stop and
report that instead of improvising the skill.
