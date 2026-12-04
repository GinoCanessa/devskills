# AGENTS.md

Canonical, machine-readable conventions for automated agents working in
**{TBD: repository name}**. This file is the single source of truth that the
`.agents/skills/dev-*` skills read before naming any build, test, or lint
command.

**Precedence.** This file is authoritative for commands, conventions, and
invariants an agent must follow. [`README.md`](README.md) is authoritative
for rationale, configuration reference, and operational detail, and is the
place to look for the "why". If this file contradicts the repository itself,
the repository wins — fix this file.

---

## What this repository is

{TBD: 1–3 sentences. What the project does, who consumes it, and the one
framing fact that settles arguments — e.g. "this is a port of X, so 'what
does X do?' is usually the deciding argument", or "this ships as a NuGet
library, so public API changes are breaking changes".}

---

## Repository layout

| Path | Contents |
|-|-|
| {TBD: `path/`} | {TBD: what lives here} |

{TBD: note which paths are gitignored, and where committed assets must live
if that is constrained.}

---

## Toolchain pins

- {TBD: SDK / runtime / compiler versions and where they are pinned
  (`global.json`, `.tool-versions`, `rust-toolchain.toml`, `.nvmrc`,
  `pom.xml` properties, …). Say whether the pin is exact or a floor.}
- {TBD: language version, nullability / strictness settings, and where they
  are set (`Directory.Build.props`, `tsconfig.json`, `pyproject.toml`, …).}
- {TBD: dependency-version strategy — e.g. central package management, lock
  files, workspace catalogs — and the rule that follows from it.}
- {TBD: local tools that must be restored before certain work.}

{TBD: if warnings are errors, say so here in its own subsection and name the
only sanctioned suppressions.}

### Read-only readiness

- {TBD: sanctioned checkout-local tool/SDK resolution and version probes,
  exact pin versus roll-forward/prerelease policy, and required native
  tools for each build track; write n/a for unrelated tracks.}
- {TBD: generated metadata/cache files that embed checkout roots, how to
  inspect their path validity read-only, and what work must be preserved.}
- {TBD: required host/client platforms, execution/privilege context,
  endpoint/path diagnostics, and capability or permission constraints.}
- **Do not provision to discover requirements.** Check only prerequisites
  for the owned scope. Installation, pin-policy changes, elevation, and
  generated-path resets need applicable authorization. A reset also needs
  a resolved in-scope path, preservation decision, and explicit approval.
- **Separate environment recovery from code failure.** Record
  `readiness-blocked` and one bounded unblock action. Retry only after a
  changed prerequisite or new diagnostic evidence; recheck affected
  prerequisites, not unrelated tools. Never spend code-attempt budgets
  on unchanged environment failures.

---

## Build

```{TBD: shell}
{TBD: full build command}
```

Scoped to a single {TBD: project / module / package}:

```{TBD: shell}
{TBD: scoped build command}
```

The expected baseline is {TBD: e.g. **0 warnings, 0 errors**}. If you see
anything else, investigate before attributing it — it may be environmental
or pre-existing. Confirm against a clean checkout or `HEAD` before calling
it a regression.

{TBD: if the repository has more than one build track (native + managed,
per-platform, publish-only checks such as AOT/ILC), give each track its own
subsection, say what each one catches that the others cannot, and say which
host platforms can run it.}

---

## Test

{TBD: name the test framework(s) and runner(s), and state explicitly which
filter syntax is valid — this is the single most common thing an agent gets
wrong.}

### Full suite

```{TBD: shell}
{TBD: full test command}
```

### Scoped — one {TBD: project / module / package}

```{TBD: shell}
{TBD: scoped test command}
```

### Focused — one class or one test

```{TBD: shell}
{TBD: focused test command}
```

**Prefer the smallest command that covers the change.** Escalate to the full
suite only when the focused run indicates you need to.
Combine related selectors in one sanctioned runner. Validation receipts
record relevant-input identity (including uncommitted changes), command,
selectors, tool/dependency versions, host/target platform, timestamp,
result/skips, limitations, and durable evidence location. Reuse only when
inputs and freshness remain valid; unknown or changed inputs invalidate
reuse. Required final, deployment, and cross-platform gates still run.

{TBD: document any gate that needs setup — hermetic caches, fixtures,
environment variables, services — with the exact setup commands. A
verification step nobody can run is not a verification step.}

---

## Lint / format

```{TBD: shell}
{TBD: lint or format command, or "No separate lint step; the build enforces
this." Do not invent one.}
```

---

## Run

```{TBD: shell}
{TBD: how to run the application / CLI / dev server locally, including any
required configuration or environment variables}
```

---

## Code style

{TBD: name the authoritative source (`.editorconfig`, `.prettierrc`,
`ruff.toml`, `rustfmt.toml`, …) and whether it is enforced by the build or
only by the editor / a formatter command.}

- {TBD: encoding, line endings, final newline, indent width per file type.}
- {TBD: the handful of rules an agent must not get wrong. Be explicit about
  rules that differ from the wider ecosystem default, and be explicit where
  the repository deliberately has **no** opinion — "X is idiomatic here, do
  not raise review findings about it" is as valuable as a rule.}
- Match the surrounding file. Consistency with neighbouring code beats any
  general preference.

### Architectural invariants

These are decisions, not preferences. Violating one is a review Blocker.

- {TBD: each invariant, why it exists, and what the sanctioned escape hatch
  is (if any). Examples of the shape: allowed dependency direction between
  projects, serialization strategy, where committed assets live, what the
  process may and may not do at startup.}
- **Documentation exploration stays documentation-only.** `dev-explore`
  may write its own slot artifacts and manifest-listed documentation
  output, never application code, dependencies, configuration, or git
  history. Static HTML assets are part of the documentation deliverable.
  Exploration and implementation slots are separate.

---

## Commit conventions

- **Conventional commits**: `<type>(<scope>): <subject>` using {TBD: the
  sanctioned type list}. Subject in the imperative, target ≤ 72 characters.
  Scope is {TBD: optional but encouraged / required / unused}.
- {TBD: required commit trailers, verbatim. Attribute a commit to the
  harness that made it; when the repository is worked from more than
  one, give each harness's trailer and never borrow another's.}
- One logical change per commit.
- When the GitHub integration below is on **and** the slot carries an
  `Issue` binding, `dev-do` adds an `Issue: #N` trailer to each phase
  commit, in addition to every trailer required above. When the
  integration is off or the slot is unbound, nothing is added.
- Agents **do not push** and **do not open pull requests** unless the user
  explicitly asks.

---

## GitHub Integration

**Off by default, in two independent ways.** A repository whose
`AGENTS.md` has **no** `## GitHub Integration` section is off. A section
whose `Enabled` row says **`no`** is equally off. In either case no skill
prompts about GitHub, and the `dev-*` loop behaves exactly as it did
before this feature existed.

The block below is **machine-managed**. This section is the **normative
definition** of both sentinel strings: every skill that reads or writes
the block reproduces the opener and the closer byte-for-byte from here,
and no skill re-derives, paraphrases, or reformats them.

<!-- >>> dev-* github integration (managed by dev-* skills) >>> -->
| Setting | Value |
|-|-|
| Enabled | {TBD: yes / no} |
| Repository | {TBD: owner/repo, or n/a} |
| Label — feature request | {TBD: e.g. `enhancement`, or n/a} |
| Label — bug report | {TBD: e.g. `bug`, or n/a} |
| Label — docs-only (additive) | {TBD: e.g. `documentation`, or n/a} |
| Changelog file | {TBD: path, `none`, or n/a} |
| Changelog entry format | {TBD: one-line description, or n/a} |
| PR opens as draft | {TBD: yes / no, or n/a} |
<!-- <<< dev-* github integration (managed by dev-* skills) <<< -->

**These sentinels are not `dev-setup`'s ignore-file sentinels.** The
ignore-file block that `dev-setup` maintains in `.gitignore` or
`.git/info/exclude` is delimited by
`# >>> dev-* skills (managed by dev-setup) >>>` and
`# <<< dev-* skills (managed by dev-setup) <<<`. That is a **different
block in a different file**, with a `#` comment prefix rather than an
HTML comment. Do not conflate the two, and never substitute one pair for
the other.

Rules for the block:

- Only `dev-setup`, `dev-issue`, and `dev-pr-open` may rewrite it, and
  only **in place** — never a second copy, never appended to the end of
  the file.
- Hand-written text outside the sentinels is never touched. Everything a
  human writes in this section survives every rewrite.
- A recorded value of `no`, `none`, or `n/a` is a **resolved answer**, not
  a missing one. It must never re-trigger a prompt on a later run.
- When `Enabled` is `no`, every other row is `n/a`.

---

## Scratch / slot convention

Local inner-loop work is organized into **slots** under `scratch/`:

```
scratch/<MMDD>-<##>/
  featurerequest.md    # authored by the dev-request skill
  bugreport.md         # authored by the dev-report skill
  approach-a.md        # authored by dev-approach (minimum change)
  approach-b.md        # authored by dev-approach (cleanest architecture)
  approach-c.md        # authored by dev-approach (unconstrained)
  approach.md          # authored by dev-approach (the judge's selection)
  plan.md              # authored by dev-plan, updated by dev-do
  review.md          # authored by dev-review
```

Use a **separate exploration slot** for `dev-explore`:

```text
scratch\<MMDD>-<##>\
  request.md           # Workflow: dev-explore; options, state, manifest
  approaches.md        # competing documentation shapes and selection
  sources.md           # source inventory and evidence map
  outline.md           # pages, sections, and question coverage
  review.md            # review of the current deliverable
  output\              # default generated documentation directory
    README.md          # Markdown entry, or index.html for HTML
```

`dev-explore` owns these artifacts, never calls the implementation or
publishing loop, and never commits. `output` may explicitly name a
dedicated documentation directory outside scratch; it must be empty or
already owned by that exploration. Existing manual edits are protected.
An exploration carries no `Issue` binding.

- `<MMDD>` is the local date (zero-padded month + day); `<##>` is a
  zero-padded two-digit slot number.
- `scratch/` is **ignored** ({TBD: `/scratch` in `.gitignore` /
  `.git/info/exclude`}). Nothing in it is ever committed.
- Because the slot is ignored, **no plan phase may declare a `scratch/` path
  as an owned path.** `plan.md` is a control file that `dev-do` edits
  continuously and never stages or commits.

---

## Agent guardrails

- Read this file before proposing any build, test, or lint command. **Never
  invent a command.** If something you need is not documented here, say so
  rather than guessing.
- Subagents follow the **subagent model policy** recorded below.
- `dev-explore` defaults to automatic decisions and uses the same model
  policy. Explicit per-run model selections do not rewrite this file.
  Its concurrency and total-child budgets include rechecks and retries;
  resuming does not reset cumulative spend.
- Do not add new linting, building, or testing tooling without being asked.
- Prefer the smallest targeted verification that covers the change; escalate
  to the full suite only when the targeted run indicates it is needed.
- Freeze a short revisioned product contract before alternatives; preserve
  dated goal deltas and distinguish user decisions from assumptions.
  Standalone execution checks settled source/plan identity before writes
  or completion reuse; stale or unknown identity returns to its owner.
- Route settled maintenance to its direct owner, bounded implementation to
  phases plus independent final review, and contested architecture or
  requested alternatives to authors and a judge. Preserve safety gates;
  extra review cycles need new evidence, stated risk, or an explicit
  request.
- Resume from existing status, relevant input fingerprints, and known
  owner/task handles; do not duplicate active or unchanged completed stages.
  Revise only affected sections and preserve execution history.
  Retained retired decisions need current owner evidence before
  source-only planning. Invalidated final evidence resumes final
  verification without reopening completed implementation phases.
- Link compact readiness/validation evidence instead of replaying ledgers.
  Keep sensitive paths and any aggregate usage/timing in supported private
  local session storage, never prompts or secrets. Missing measurements
  remain unavailable; do not invent cache settings or switch models from
  unmatched aggregates.
- Use repository-relative paths and safe service IDs/routes in bug
  reports. Keep exact sensitive or outside locations private and mark
  necessary privacy redactions without otherwise rewriting evidence.
- Briefs state the required behavior explicitly. Never offer a refusal
  or removal fallback for behavior that already works on the main
  development branch.
- {TBD: repository-specific guardrails — ledger files that must stay
  current, directories that are off-limits, generated code that must not be
  hand-edited, external trees the agent is expected to consult.}

### Subagent model policy

Every `dev-*` skill reads this policy before dispatch. Each fanning-out
skill classifies its roles by task and by **reasoning** / **mechanical**
tier. **An absent or unreadable policy means `uniform`.** Resolve
assignments with the installed skills' shared
`dev-plan\references\model-assignment.md` contract; missing explicit
assignments or unavailable capabilities block dispatch, not fall back.

| Setting | Value |
|-|-|
| Policy | {TBD: uniform / tiered / role-based / auto} |
| Mechanical-tier model | {TBD: confirmed model id under tiered; otherwise n/a} |

- **`uniform`** — every sub-agent runs the spawning agent's model
  configuration, whatever its role.
- **`tiered`** — a sub-agent in a **reasoning** role runs the spawning
  agent's configuration; a sub-agent in a **mechanical** role runs the
  recorded mechanical-tier model.
- **`role-based`** (alias **`role`**) — use the confirmed role assignments
  below. Match the specific task role first, then its engineering or
  documentation domain, then `default`. Route by activity, not file
  type: a plan for application changes is engineering work even when it
  is written in Markdown.
- **`auto`** — use the harness's documented automatic-selection mechanism.
  An omitted model field counts only if it requests auto, not inheritance.

#### Role assignments

{TBD: under role-based, record the confirmed Role / Selection table with
optional orchestration, planning, judging, review, engineering,
documentation, discovery, and verification rows, plus a required default.
A selection is an available model ID with supported confirmed options,
`inherit`, or `auto`; a pool written `one of: <id>, <id>`, from which
exactly one member runs each task; or, for review only, a bare list
`<id>, <id>` in which every model runs an independent pass. Qualify IDs
as `<provider>:<model-id>` when more than one provider is recorded.
Otherwise replace this paragraph with n/a.}

#### Providers

{TBD: when selections name more than one provider, record the Provider /
Native harness / Dispatch from another harness table: each provider key,
the harness whose own catalog serves it, and the confirmed mechanism
another harness uses to reach it, or `none`. Spell every model ID as
that provider's catalog spells it. Otherwise replace this paragraph
with n/a.}

Under `role-based`:

- **A pool distributes; a review list multiplies.** The orchestrating
  owner assigns each pooled task to exactly one member and records the
  member and the reason. Every model in a review list reviews the whole
  scope in its own fresh context before findings are combined, however
  small the change; one model playing two roles does not count as two
  reviews. This governs every review that runs — it does not add a
  review where the loop would not have run one.
- **Spread independent work; keep continuations together.** Balance
  independent tasks across pool members, and run them in parallel only
  when their owned paths and the interfaces they change do not overlap;
  otherwise serialize. Fix rounds, retries, and resumes stay with the
  member that did the work unless it is unreachable or stuck; record any
  reassignment and why.
- **An unreachable model is reported, never replaced.** A pool carries
  on with its reachable members and records the one that dropped. Any
  other required model that cannot be reached blocks until the user
  grants an explicit exception.
- **A user override covers its stated scope only** and does not change
  this policy.

Keep model IDs here, never in portable skills or agent front matter;
pass each resolved selection through the harness's dispatch controls.
Preserve concurrency and total-child budgets; count each review-model
invocation and recheck. An assignment cannot change a running caller:
launch the orchestrator or other in-process owner with the selected
configuration, and report a mismatch rather than pretending to switch.
A caller that is a member of its role's pool already satisfies it.

A recorded value here is a **resolved answer**. `dev-setup` asks once and
does not re-prompt on refresh unless a policy change was requested or
the recorded selection is incomplete or unsupported.
