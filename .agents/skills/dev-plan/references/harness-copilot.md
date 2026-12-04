# Harness Adapter: Copilot CLI

Read `harness.md` first. This adapter is owned and reviewed by Copilot
CLI sessions. It was carried over from the layout that preceded the
harness split and has not been re-verified since; check the live tool
list before relying on any line of it.

**You are in this harness when** your dispatch tool is `task`, taking an
`agent_type`.

## Discovery

- Skills are expected to be discovered from `.agents\skills\`. Confirm
  that they appear in the session's skill list after installing.
- **Role wrappers are loaded from `.github\agents\dev-*.md`.** Each
  carries `name`, `description`, a `tools` list in this harness's tool
  ids, and `user-invocable: false`, and a body that points at the role
  brief.
- Skills and wrappers load at session start; start a fresh session to
  pick up a change. A skill whose `description` exceeds 1024 characters
  is dropped without an error.

## Built-In Slots

| Slot | Agent |
|-|-|
| discovery | `explore` |
| command-run | `task` |
| critique | `rubber-duck` |
| diff-review | `code-review` |
| general | `general-purpose` |

## Named Roles

- **Dispatch by name:** `agent_type` is the role name. When a wrapper is
  not loaded, use `general-purpose` and hand the brief by path, with the
  access rule stated in prose.
- **Access is enforced** by the wrapper's `tools` list. The reviewers
  keep a shell, so keep the read-only prose.
- A typed dispatch starts in a fresh context.

## Models

Pass the resolved model through the dispatch control. Only this
harness's catalog is reachable natively; any other provider goes through
the mechanism in the target's `#### Providers` table.
