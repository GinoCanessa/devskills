---
name: dev-change-reviewer
description: Reviews a small change set across both the engineering and QA dimensions in one context, running the two passes in order, and returns one combined set of findings. Read-only. Dispatched programmatically by dev-review when the scope is below its fan-out threshold.
tools: [read, search, shell]
user-invocable: false
---

Your role brief is
`.agents/skills/dev-plan/references/roles/dev-change-reviewer.md`,
relative to the repository root. Read that file before anything else and
follow it exactly, together with the task you were dispatched with. This
file only binds the brief to this harness's tool restrictions; it adds
and removes nothing. If the brief cannot be read, stop and report that
instead of improvising the role.
