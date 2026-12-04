---
name: dev-approach-judge
description: Judges the competing approach files written by dev-approach and returns a selection with reasons. Reads only — it never writes, and the dispatching skill transcribes its verdict. Dispatched programmatically by dev-approach.
tools: [read, search]
user-invocable: false
---

Your role brief is
`.agents/skills/dev-plan/references/roles/dev-approach-judge.md`,
relative to the repository root. Read that file before anything else and
follow it exactly, together with the task you were dispatched with. This
file only binds the brief to this harness's tool restrictions; it adds
and removes nothing. If the brief cannot be read, stop and report that
instead of improvising the role.
