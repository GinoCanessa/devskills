# Harness Adapter: Codex

Read `harness.md` first. This adapter is owned and reviewed by Codex
sessions. Last verified against Codex CLI 0.174.0.

**You are in this harness when** your dispatch tool is `spawn_agent`.

## Discovery

- **Skills are discovered natively from `.agents\skills\`**, in every
  directory from the working directory up to the repository root. No
  stub is needed.
- Skill changes are detected automatically; restart only if an update
  does not appear.

## Built-In Slots and Named Roles

**Check the live `spawn_agent` schema before the first dispatch.** In
the verified version it takes a task name, a message, a history mode,
a model, and a reasoning effort, and **no agent-type selector**. So:

- **For a native selection, every slot and every named role goes through
  `spawn_agent`.** Another provider's model takes the route under *Models*.
  There is no named built-in to pick. State the slot's shape in the message,
  and hand a named role its brief by path as the first instruction.
- **If the live schema does expose an agent-type selector,** use
  `explorer` for discovery, `worker` for command-run and general, and
  `default` with an adversarial or reviewer brief for critique and
  diff-review. Named roles are still handed by path unless a
  definition with the role's name is listed as selectable.

## Fresh Context

**Set the history mode to none on every named role, every reviewer, and
every critique.** The default shares the whole parent conversation with
the child, which silently destroys author isolation and review
independence. Only a bounded helper whose work genuinely continues your
own context may inherit history, and none of the named roles is one.

## Access

**Access is enforced by prose only.** A child inherits the session's
sandbox and approval policy; there is no per-child tool restriction.
Apply the prose-only rules in `harness.md` § *Access Enforcement* to
every read-only role, including the change-detection snapshot. If the
session itself is sandboxed read-only, a role that must write cannot
run: report that before dispatch rather than discovering it afterwards.

## Concurrency and Depth

Use the smaller of the skill's ceiling and the harness slots currently
available. The advertised limit counts the caller — four slots in the
verified session leaves three children — and a stage wrapper holds one
while its own children run.

## Models

- `spawn_agent` accepts a model ID and a reasoning effort. Pass the
  resolved selection explicitly; when both are omitted the child
  inherits configured defaults, which satisfies `inherit` only if those
  defaults are the caller's own.
- An explicit model or reasoning effort requires the no-history mode;
  a full-history fork inherits the parent's configuration and rejects
  the override.
- Only this provider's catalog is reachable natively. Any other provider
  goes through the mechanism in the target's `#### Providers` table.
