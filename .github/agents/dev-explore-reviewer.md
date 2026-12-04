---
name: dev-explore-reviewer
description: Reviews generated documentation against its questions, evidence, output boundary, and Markdown or static HTML contract. Returns findings without editing files. Dispatched by dev-explore.
tools: [read, search, shell, web_fetch]
user-invocable: false
---

Your role brief is
`.agents/skills/dev-plan/references/roles/dev-explore-reviewer.md`,
relative to the repository root. Read that file before anything else and
follow it exactly, together with the task you were dispatched with. This
file only binds the brief to this harness's tool restrictions; it adds
and removes nothing. If the brief cannot be read, stop and report that
instead of improvising the role.
