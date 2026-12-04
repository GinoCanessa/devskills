# Model Assignment Contract

Resolve model selection before dispatch, independently of whether a task
warrants delegation. Read the target's `AGENTS.md` under
`## Agent guardrails` / `### Subagent model policy`. If `AGENTS.md` is
absent, use the skill's documented `README.md` / `CONTRIBUTING.md`
fallback and state the source. An absent or unreadable policy means
`uniform`; report that fallback. A present unknown policy or an incomplete
explicit assignment is a blocker, not permission to fall back.

## Policies

- **`uniform` means the same configuration.** Every child inherits the
  spawning agent's model and applicable model options. Do not rely on a
  built-in agent's cheaper default when that would change the selection.
- **`tiered` preserves the two-tier policy.** Reasoning roles inherit the
  spawning agent's configuration; mechanical roles use the recorded
  `Mechanical-tier model`. A built-in is suitable only when its effective
  selection satisfies that policy; its name is not proof of its model.
- **`role-based` selects by task.** Normalize `role` to `role-based`.
  Read the `Role assignments` table and resolve the rules below. Tier
  classifications still describe the work; they do not override an
  explicit role assignment.
- **`auto` delegates selection to the harness.** Use its documented
  automatic-selection mechanism, not a model chosen by the skill, the
  mechanical tier, or an assumed inheritance default.

An explicit user assignment for this task overrides repository settings
for that scope only. Record its source; never rewrite `AGENTS.md` as a
side effect of dispatch. Preserve legacy per-run overrides where the
calling skill documents them; reject incompatible selectors.

## Role Assignments

Use this target-configured table beneath the policy settings:

```markdown
#### Role assignments

| Role | Selection |
|-|-|
| orchestration | <model-id> |
| planning | <model-id> |
| judging | <model-id> |
| review | <provider>:<model-id>, <provider>:<another-model-id> |
| engineering | one of: <provider>:<model-id>, <provider>:<another-model-id> |
| documentation | <model-id> |
| discovery | inherit |
| verification | auto |
| default | inherit |
```

Rows other than `default` are optional. `default` is required under
`role-based`. This is a schema example, not a proposed assignment.
A selection takes one of three shapes:

- **A single selection** is an available model ID with any explicitly
  confirmed supported options, `inherit`, or `auto`. `inherit` means the
  spawning configuration; `auto` has the same harness semantics as the
  policy.
- **A pool, written `one of: <id>, <id>`, distributes the role.** Exactly
  one member runs each task; § *Pools and Distribution* decides which.
  Any role may carry a pool. Members are distinct concrete model IDs,
  never `inherit` or `auto`: a member nobody can name cannot be balanced
  against, recorded, or resumed.
- **A bare list, `<id>, <id>`, is valid only for `review`** and means
  every listed model runs its own independent pass. It requires
  concrete model IDs so each requested model is identifiable.

The `one of:` prefix is the whole difference between "any one of these"
and "all of these", so never infer it. A bare list on a row other than
`review` is ambiguous: reject it and ask which was meant. A `review`
pool is legal and selects one reviewing model per review; it does not
satisfy a requirement for independent passes from several models.

**Qualify a model ID with its provider when more than one provider is in
play.** Write `<provider>:<model-id>`, where the provider is a key from
the target's `#### Providers` table and the ID is spelled exactly as
that provider's own catalog spells it. The same model can carry
different IDs in different catalogs; never respell a recorded ID to
match the harness you happen to be running in. An unqualified ID belongs
to the current harness's native catalog.

Reject duplicate rows, duplicate members, conflicting options, unknown
roles, unresolved names or providers, and a one-member pool. Do not
guess which model a friendly name denotes; resolve it against current
harness capabilities.

**Resolve specific work before its domain, then use the default.**

1. Match the task role: `orchestration`, `planning`, `judging`, `review`,
   `discovery`, or `verification`.
2. If no such row exists, match its work domain: engineering or
   documentation. Review of documentation falls back to documentation;
   review of application changes falls back to engineering. For genuinely
   mixed work without a primary domain, proceed to `default`.
3. Use `default` if neither matches. Never infer an unrecorded model.

`review` includes code/QA/documentation review and adversarial critiques.
`planning` includes approach authors and plan authors; `judging` is the
selection between alternatives. `engineering` is implementation or
debugging; documentation is intake writing, source synthesis, and
documentation delivery. Discovery and command execution retain their own
roles even when performed inside planning, engineering, or review.
Publishing has neither domain and uses `default` when no explicit
task-scoped user assignment applies.

**The domain follows the deliverable, not its file format.** A plan for
application changes is engineering work even when written in Markdown;
a plan for documentation-only delivery has the documentation domain.
Orchestration itself has neither domain and falls back to `default`
without an orchestration row.

**Classify the work, not the agent wrapper.** A stage runner executing a
plan is planning; one executing implementation is engineering, or
documentation for a documentation-only phase. An approach coordinator is
planning. A review-stage coordinator is orchestration: it owns one report
and dispatches the selected read-only reviewers. Never run multiple
artifact-writing coordinators to satisfy a review-model list. A fallback
agent retains the original task role, domain, and resolved selection.

## Pools and Distribution

A pool trades a fixed assignment for throughput: independent tasks spread
across models, and across providers with separate rate limits and usage
budgets. Resolve each task to **exactly one** member, in this order, and
stop at the first rule that decides:

1. **A task-scoped user assignment wins.** It applies to its stated scope
   only and does not change the pool.
2. **Continuation keeps its member.** A fix round, retry, recheck,
   revision, or resume of work a member already started stays with that
   member, which holds the context and the reasoning behind it. Reassign
   only when the member is unreachable, or blocked with its attempt
   budget spent and no new evidence to try. Before reassigning, confirm
   the previous owner has stopped and reconcile its partial writes, then
   record the successor and why. A later phase that builds on an earlier
   one is new work, not a continuation, unless the plan says they must
   share an owner.
3. **Unreachable members drop out.** A member the current harness cannot
   dispatch to (see § *Harness Resolution and Running Callers*) is not a
   candidate. Choosing among the reachable rest is the assignment working
   as recorded, not a substitution, but record the member that dropped
   and why. A pool with no reachable member is a blocker.
4. **In-process work stays in-process when the caller is a member.** A
   running caller that is itself a pool member satisfies the assignment
   for work its skill does directly; do not delegate that work to
   another member merely to rebalance.
5. **Otherwise balance.** Give the task to the reachable member with the
   fewest tasks active or already assigned in this run; break a tie in
   listed order. Honor a recorded weighting or preference if the
   target's `AGENTS.md` states one. Do not weigh members by guessed
   price, speed, or quality.

**One task, one member.** Never run the same task on two members to
compare the results: that is a contest, and a contest is commissioned
through the approach stage, not improvised here. Never split one
indivisible unit of work across members either.

**A pool grants no concurrency.** Run members in parallel only where the
owning skill already permits parallel work: disjoint owned paths, no
shared interface still being changed, and room under its concurrency and
total-child ceilings. Otherwise serialize, alternating members if that
serves balance. Distribution chooses *who*; the owning skill still
decides *whether* and *when*.

**Independent review stays independent.** A reviewer never shares
context with the session that produced the work, whichever member
produced it. When `review` lists several models, the member that
implemented may still be one of the reviewers, in a fresh context.

**Record the choice before dispatch.** For every pooled dispatch, record
the pool, the chosen member, and the deciding rule in the owning skill's
existing evidence records. A resume reads that record rather than balancing
again: rebalancing on resume would silently move work in progress.

## Harness Resolution and Running Callers

Inspect the current harness's supported dispatch controls and available
models before accepting assignments. Bind provider-qualified identities
when the catalog requires them; preserve confirmed reasoning or other
model options only where supported. Do not invent a model ID, provider,
option, or automatic-selection API.
Do not carry model-specific options to another selection unless they
were explicitly confirmed and are supported there.

**Skills run under more than one harness, and each harness reaches a
different catalog.** A selection is **reachable** when the current
harness can dispatch a child on exactly that model: natively, when the
selection's provider is the harness's own; or through the cross-provider
mechanism recorded for that provider in the target's `#### Providers`
table, or one the host exposes and documents. Verify reachability from
the live catalog and tool list, never from the provider's name.

```markdown
#### Providers

| Provider | Native harness | Dispatch from another harness |
|-|-|-|
| <provider> | <harness> | <mechanism, or `none`> |
```

Use only a recorded or host-documented mechanism. Never improvise one —
shelling out to another vendor's command-line client, for example —
unless the table names it: an improvised bridge carries none of the
role's tool restrictions, budgets, or evidence. A dispatch control may
take an alias or a family name rather than a full ID; use it only when
the catalog maps it to the recorded model, and record the actual model
as unavailable when the harness does not report it.

An unreachable single selection, or an unreachable member of a `review`
list, is a blocker: report the model, the provider, and what is missing,
and request an explicit exception or a correctly equipped invocation.
Only a pool tolerates an unreachable member, under § *Pools and
Distribution*.

For `auto`, use a native automatic selector when available. Omit a model
field only when the harness documents that omission requests automatic
selection; omission that inherits a fixed parent model is **not** auto.
An automatic permission, approval, or execution mode is not automatic
model selection.
Agent-definition or built-in defaults must not override the requested
selection. If an agent API cannot express it, use an available supported
dispatch mechanism that preserves its role and tool restrictions, or stop
with the unsupported capability. Never silently substitute a model,
provider, policy, or less restrictive agent.

**Configuration cannot change a running caller.** Apply orchestration
and other in-process assignments when launching that caller through the
harness. A caller that is a member of its role's pool already satisfies
it. If a required assignment differs from the current caller, report
the mismatch and request a correctly configured invocation, or use a
supported user-authorized single-owner handoff. Do not claim a switch
occurred, spawn a duplicate owner, or change global harness defaults.
Under auto, distinguish a caller launched with automatic selection from
children whose selection is still to be resolved.

Never put a `model:` pin in a portable agent definition. Supply resolved
selections through runtime controls; retain its role brief and tool
restrictions, including read-only review and no-delegation constraints.

## Multiple Review Models and Budgets

**Every selected review model independently covers each required scope.**
First choose the skill's scope/track branch. Then expand each required
reviewer invocation once per selected model. A small combined review with
two models needs two independent combined reviewers. Separate engineering
and QA tracks with two models need four invocations, not one model per
track. Do not share findings until synthesis, collapse the models into a
single prompt, or choose just the first model. Only the original owning
skill writes the final report and merges duplicate findings.

Preserve concurrency and total-child ceilings. Serialize to fit
concurrency; every selected-model invocation, failure, retry, and recheck
counts toward existing budgets. A pooled task counts once, for the
member that ran it; a reassignment counts again. Reserve all mandatory
model/track combinations and planned rechecks before optional discovery.
If they cannot fit the total budget, surface the required count and
request an explicit budget or scope decision before dispatch; never
raise a ceiling or drop a requested model silently. A retry or recheck
preserves the affected model assignment and scope.

## Evidence and Resume

Record the effective policy, task role/domain, selection, configuration
source, and any automatic-selection mechanism in the owning skill's
existing options/identity or evidence records. Record the actual model
only when the harness exposes it; otherwise mark it unavailable, not
inherited or guessed. Keep private runtime identifiers in private
session metadata.

Include effective assignments in relevant stage and reviewer identities;
for a pooled role that is the chosen member, not the pool.
A policy change alone does not replay unaffected work; a changed
assignment invalidates reuse of the affected review/dispatch evidence.
Adding or removing a pool member does not invalidate work a remaining
member already completed.
Resume known active owners rather than starting duplicates. Model
selection never grants extra writes, delegation, publishing, or budget.
