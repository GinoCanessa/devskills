# Harness Contract

The `dev-*` skills run under more than one agent harness, often in the
same repository and sometimes within one slot: a plan written under one
harness is executed or reviewed under another. So there is **one body
and a thin harness layer**. The skills, the role briefs, and the shared
contracts are a single copy that never names a harness-specific agent or
tool. Everything that differs lives in this file's adapters:

| Harness | Adapter |
|-|-|
| Claude Code | `harness-claude-code.md` |
| Codex | `harness-codex.md` |
| Copilot CLI | `harness-copilot.md` |

Read this file and **your own harness's adapter** before the first
dispatch. Do not read the other adapters: they describe tools you do not
have.

## Identify the Harness

**Identify the harness from the live tool list, never from the model you
are or from which directories exist.** Each adapter opens with the
dispatch tool that identifies it. A repository normally carries the
discovery files of several harnesses at once, and any harness can run
any provider's model, so neither is evidence. If no adapter matches,
say which dispatch tools you do have, treat every named role and
built-in slot as unavailable, and do in-process only the work the
owning skill allows in-process; anything it requires a separate context
for is a blocker.

## Built-In Slots

A skill names the **slot** a piece of delegated work needs. The adapter
names the agent that fills it.

| Slot | Work | Shape |
|-|-|-|
| discovery | Locate files, symbols, call sites, sources | read-only; returns locations and observations |
| command-run | Run a documented build, test, or lint command | returns pass/fail and only the failing output |
| critique | Adversarial critique of a plan, approach, or finding | read-only; returns objections with evidence |
| diff-review | Review an existing diff outside the review stage | read-only; returns findings |
| general | Work needing judgment and the full toolset | bounded by the dispatching brief |

When the adapter has no dedicated agent for a slot, use its general
dispatch and state the slot's shape in the brief, including read-only
where the table says so. A built-in's default model never overrides the
selection resolved under `model-assignment.md`.

## Named Roles

The role briefs live in `roles\`, one file per role. The brief is the
role; a harness-specific wrapper, where one exists, only binds it to
that harness's tool restrictions and contains no instructions of its
own.

| Role | Access |
|-|-|
| `dev-approach-author` | read, search, edit; no shell |
| `dev-approach-judge` | read, search; no edit, no shell |
| `dev-eng-reviewer` | read, search, shell; no edit |
| `dev-qa-reviewer` | read, search, shell; no edit |
| `dev-change-reviewer` | read, search, shell; no edit |
| `dev-explore-reviewer` | read, search, shell, web fetch; no edit |
| `dev-implementer` | read, search, edit, shell |
| `dev-stage-runner` | unrestricted, including dispatch |

- **Dispatch a role by name where the adapter says the harness loads
  the wrapper; otherwise hand the brief by path.** Open the dispatch
  with the absolute path of the role's brief and the instruction to
  read it first and follow it exactly. Either way it is the same file,
  so a role behaves identically wherever it runs.
- **A named role always starts in a fresh context.** It receives paths
  and a bounded task, never the dispatcher's conversation. The adapter
  says how to guarantee that; where the harness shares history by
  default, turning that off is mandatory, not a preference.
- **Never widen a role.** Dispatching a read-only role through a route
  that grants more access than the table does not change what the role
  may do. A fallback agent keeps the original role, its access, and its
  resolved model selection.

## Access Enforcement

The table above is enforced by the harness where the adapter says so,
and **by prose everywhere else**. Know which you have:

- **Enforced.** Still state the read-only rule in the brief for any role
  with shell access: a shell cannot tell an inspection from a mutation.
- **Prose only.** State the access rule in the brief, and bracket every
  read-only dispatch with a change-detection snapshot. Before dispatch
  and after return, compare `HEAD`, the index entries, and content
  fingerprints of the tracked and untracked files in scope, including
  any ignored artifact handed to the role. A status listing alone is
  not enough: an already-modified file shows the same entry before
  and after a further edit. Report every changed path and any other
  writer active in the same checkout, since a difference does not by
  itself say who made it; do not silently revert or keep the change.
  Record this as change detection only, with the role's access
  enforced by prose.

An adapter that cannot provide even prose isolation for a role — no
separate context at all — cannot run that role. That is a blocker, not
a reason to do the role's work in the dispatching context.

## Concurrency and Depth

A skill's `max_subagents` is its own ceiling. The harness has ceilings
too: concurrent children, and how deep a child may itself dispatch.
The effective limit is the smaller one, and **a stage wrapper occupies a
harness slot** even though its skill does not count itself. When depth
would stop a stage from dispatching its own reviewers or implementers,
report it to the dispatching owner, which dispatches those leaf roles on
the stage's behalf; the stage still owns its artifact and its synthesis.

## Models and Other Providers

Resolve every selection under `model-assignment.md`. The adapter says
what the harness's dispatch control accepts and which catalog it can
reach. A selection on another provider needs the cross-provider
mechanism recorded in the target's `#### Providers` table. Through such
a mechanism a role is always handed by path, starts fresh, and has its
access enforced by prose unless the mechanism itself restricts it.

## Attribution

Commit trailers come from the target's `AGENTS.md`. Attribute a commit
to the harness and session that actually made it. Never write another
harness's co-author or session trailer, and never invent a session
identifier the running harness does not expose.

## Ownership of the Adapters

**Each adapter is reviewed by its own harness.** A change to an adapter,
or to that harness's wrappers and discovery stubs, is checked in a live
session of that harness against its actual tool list, by a model
running there. A claim another harness's session makes about tools it
cannot see is a hypothesis, not a review. Each adapter records the
harness version it was last verified against; treat anything it says
as possibly stale beyond that version and check the live tool list.
