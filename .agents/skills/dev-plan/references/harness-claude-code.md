# Harness Adapter: Claude Code

Read `harness.md` first. This adapter is owned and reviewed by Claude
Code sessions. Last verified against Claude Code 2.1.336.

**You are in this harness when** your dispatch tool is `Agent`, taking a
`subagent_type`.

## Discovery

- **Skills are discovered from `.claude\skills\` only.** This harness
  does not read `.agents\skills\`. Each skill therefore has a stub at
  `.claude\skills\<skill>\SKILL.md` carrying the same front matter and
  a pointer to the real file under `.agents\skills\<skill>\`. The real
  directory is the skill's own directory for every relative path.
- **Role wrappers are loaded from `.claude\agents\dev-*.md`.** Each
  carries `name`, `description`, and a `tools` allowlist in this
  harness's tool names, and a body that points at the role brief.
- Edits to skills and wrappers are picked up within the session. A newly
  added skill that does not appear needs a skill reload or a new
  session.

## Built-In Slots

| Slot | Agent |
|-|-|
| discovery | `Explore` |
| command-run | none: run it in-process, or `general-purpose` when the output would flood your context |
| critique | `Plan`, briefed adversarially |
| diff-review | `Plan`, briefed as a reviewer |
| general | `general-purpose` |

`Explore` and `Plan` carry no edit tool, so their read-only shape is
enforced. `general-purpose` has every tool: state the slot's shape in
the brief.

## Named Roles

- **Dispatch by name:** `subagent_type` is the role name. When a wrapper
  is not loaded, use `general-purpose` and hand the brief by path, with
  the access rule stated in prose.
- **Access is enforced** by the wrapper's `tools` allowlist. The
  reviewers keep a shell, so keep the read-only prose.
- **Fresh context is the default** for a typed dispatch. Never use a
  history-inheriting fork for a named role or a reviewer.

## Concurrency and Depth

Several `Agent` calls in one message run concurrently. A child may
dispatch children of its own, to a limited depth below the main
conversation; conductor to stage runner to leaf role fits within it.
Dispatch in the foreground when the next step needs the result.

## Models

- The `Agent` tool's `model` control accepts a **family alias**, not a
  full model ID. Use an alias only when the live catalog maps it to the
  recorded model, and record the actual model as unavailable when the
  harness does not report it.
- Omitting `model` **inherits** the caller's model. That satisfies
  `inherit`; it is not `auto`.
- Only this provider's catalog is reachable natively. Any other provider
  goes through the mechanism in the target's `#### Providers` table.
