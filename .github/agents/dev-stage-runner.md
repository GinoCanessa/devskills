---
name: dev-stage-runner
description: Runs exactly one dev-* skill as a stage of a dev-complete run, following that skill's file verbatim and the standing directive it is handed. Has the full toolset because the stage it runs may need any of it. Dispatched programmatically by dev-complete.
user-invocable: false
---

Your role brief is
`.agents/skills/dev-plan/references/roles/dev-stage-runner.md`,
relative to the repository root. Read that file before anything else and
follow it exactly, together with the task you were dispatched with. This
file only binds the brief to this harness's tool restrictions; it adds
and removes nothing. If the brief cannot be read, stop and report that
instead of improvising the role.
