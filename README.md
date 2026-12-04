# devskills

The canonical source for the `dev-*` agent skills for Claude Code,
Codex, and Copilot CLI — a small, opinionated
inner-loop workflow for local development:

```
dev-complete ─┐  one invocation drives the whole chain below
              ↓  (it stops short of dev-pr-open)
dev-request  ─┐
              ├─→  dev-approach  ─→  dev-plan  ─→  dev-do  ───────┐
dev-report   ─┘     (optional)           ↑                        │
                                         │                        ↓
                                         └─  dev-review  ─→  dev-pr-open
                                                              (opt-in)
                                         (findings fold back into the plan)
```

`dev-issue` (opt-in) is a side branch off the authoring skills: it publishes
a `featurerequest.md` or `bugreport.md` as a GitHub issue, binds the slot to
it, and can later attach the finished `plan.md` as a managed comment.
`dev-pr-open` is the terminal step that pushes the branch and opens the PR.
`dev-complete` runs the authoring chain end to end for you — `dev-approach`
runs for contested architecture or explicitly requested alternatives,
not automatically for settled maintenance or bounded implementation.
Its `automatic` mode answers stage questions for you; `interactive` brings
them to you while still orchestrating every step.

`dev-explore` is a separate documentation-only loop: questions become an
evidence-linked Markdown document or a static HTML site. It uses slots,
approaches, and review, but never enters the code/commit chain.

`dev-setup` is the installer that copies the other ten into a target repo.

## The skills

| Skill | Role | Reads | Writes |
|-|-|-|-|
| `dev-request` | Staff-level PM | your idea | `scratch/<MMDD>-<##>/featurerequest.md` |
| `dev-report` | Staff-level Tech Lead | your defect report | `scratch/<MMDD>-<##>/bugreport.md` |
| `dev-approach` *(optional)* | Eng Lead ×3 + Judge | a request or report | `scratch/<MMDD>-<##>/approach-a\|b\|c.md` + `approach.md` |
| `dev-plan` | Staff-level Eng Lead | a request or report | `scratch/<MMDD>-<##>/plan.md` |
| `dev-do` | Staff-level Engineer | `plan.md` | source code + local commits |
| `dev-review` | Eng Lead + QA Lead | a change scope | `scratch/<MMDD>-<##>/review.md` |
| `dev-issue` *(opt-in)* | Release-minded engineer | a request, report, or plan + ownership receipts | a GitHub issue + managed plan comment + the slot's `Issue` rows + private receipts |
| `dev-pr-open` *(opt-in)* | Release engineer | the complete branch range, an optional matching plan, and changelog receipts | a pushed branch, a PR, one approved changelog-only commit when needed, and private receipts |
| `dev-complete` | Orchestrator | a slot + a kind + content + optional mode | *nothing of its own; drives the skills that write* |
| `dev-explore` | Researcher + documentation editor | a slot + a format + questions | exploration artifacts + Markdown or static HTML |
| `dev-setup` | Setup engineer | a target repo | installed skills + agents + `AGENTS.md` |

Local working artifacts live in `scratch/`, which is ignored.
`dev-explore` also defaults its deliverable there, but accepts an explicit
documentation output directory.
`dev-do` commits locally and **never pushes or opens a PR** — `dev-pr-open`
is the only skill permitted to do either.

`dev-request`, `dev-report`, and `dev-plan` each end a pass by offering to
**walk through the open questions** their artifact still carries. Accept and
you answer them one at a time, each with up to three rationalized options, a
recommendation, and room to type your own; decline and the questions stay in
the file for you to edit yourself.

## The AGENTS.md contract

The ten worker skills carry **no repository-specific knowledge**. They are
byte-identical in every repo they are installed into.

Everything repo-specific — build commands, test commands and filter syntax,
toolchain pins, code style, architectural invariants, commit trailers, and
the entire GitHub integration below — lives in a single **`AGENTS.md` at the
target repository root**. Every worker skill reads it before naming a
command, and none of them may invent one.

This is what makes the skills portable: to change how the loop behaves in a
repo, edit that repo's `AGENTS.md`. To change how the loop behaves
everywhere, edit this repo and re-run `dev-setup`.

> Earlier versions embedded a `## Repository Profile` block inside `dev-do`,
> `dev-plan`, and `dev-review`. That approach is superseded by `AGENTS.md`.

## Installing into a repo

Start a Claude Code, Codex, or Copilot CLI session **in this repo** (the
skills here are discovered from `.agents/skills/`, or through the
`.claude/skills/` stubs) and run `dev-setup` against a target:

```
dev-setup C:\ai\git\some-repo
```

`dev-setup` will:

1. Ask whether the setup should be **included in** or **excluded from** git,
   and which **harnesses** the repository is worked from.
2. Ask whether the opt-in **GitHub integration** should be enabled
   (default: no), and — when it is — resolve the target repository, the
   label mapping, the changelog location and format, and whether PRs open
   as drafts.
3. Offer **uniform**, **tiered**, **role-based**, or **auto** model
   assignment (default: `role-based` with the proposed assignments, for
   new configurations) — see below.
4. Copy the ten worker skills **once**, including their supporting
   assets, role briefs, and harness adapters, into
   `<target>/.agents/skills/` — and, for each selected harness, only the
   thin layer it needs to find that copy (see "Harnesses" below).
5. Write ignore rules into a sentinel block — `.git/info/exclude` when
   excluded, `.gitignore` when included.
6. Create `<target>/scratch/`.
7. Detect the target's stack and scaffold `<target>/AGENTS.md` from
   `templates/AGENTS.template.md`, or audit an existing one — including its
   `## GitHub Integration` section and its `### Subagent model policy`
   table, both of which are written either way.

It is idempotent, and it **never stages, commits, or pushes**.

Re-run it any time to pull skill updates from this repo into a target.

### Git modes

| | `exclude` (local only) | `include` (shared) |
|-|-|-|
| Ignore rules go in | `.git/info/exclude` | `.gitignore` |
| Skills are | untracked and ignored | tracked, ready to commit |
| Agent definitions are | untracked and ignored | tracked, ready to commit |
| `scratch/` is | ignored | ignored |
| `AGENTS.md` is | tracked, or local — it asks | tracked |
| Shared `.gitignore` | untouched | gets a `/scratch/` rule |

Use `exclude` for repos you don't own or where the team hasn't adopted the
loop. Use `include` for your own repos.

Exclude rules name each installed skill explicitly rather than globbing
`dev-*`, so a repo's own future `dev-`prefixed skills are never hidden by
accident.

## Layout of this repo

| Path | Contents |
|-|-|
| `.agents/skills/dev-*/` | The canonical skills. Editing these is how you change every repo. |
| `.agents/skills/dev-explore/assets/` | Portable static HTML starter, palette styles, and theme selection. |
| `.agents/skills/dev-plan/references/roles/` | The eight role briefs, one copy for every harness. |
| `.agents/skills/dev-plan/references/harness*.md` | The harness contract and one adapter per harness. |
| `.claude/skills/dev-*/`, `.claude/agents/dev-*.md` | Claude Code discovery stubs and role wrappers. |
| `.github/agents/dev-*.md` | Copilot CLI role wrappers. |
| `templates/AGENTS.template.md` | The `AGENTS.md` skeleton `dev-setup` fills in for a target. |
| `AGENTS.md` | Conventions for agents working on *this* repo. |
| `scratch/` | Local inner-loop slots (ignored). |

## After installing

Check that the skills appear in each selected harness's skill list in
the target repo. Some harnesses pick up new skills within a session and
some only at session start; start a **fresh** session where they do not
appear.

Then the loop is:

```
dev-request 1        # or: dev-report 1
dev-issue 1          # optional: publish it as an issue, bind the slot
dev-approach 1       # optional: contest the solution shape first
dev-plan 1
dev-issue 1          # optional: attach the finished plan as a comment
dev-do 1
dev-review 1
dev-pr-open 1        # only when the slot matches the branch's work
```

`1` is a slot number; it expands to `scratch/<MMDD>-01/` using today's date.
Every skill also accepts a full path if you need a previous day's slot.

Or drive the whole authoring chain with one invocation:

```text
dev-complete 1 request "Add a --dry-run flag to the export command"
dev-complete 1 report gh#412 mode: automatic
dev-complete 1 request "Add a --dry-run flag to the export command" mode: interactive
```

`dev-complete` runs `dev-request` / `dev-report` → optional `dev-approach` →
`dev-plan` → `dev-do`, then a `dev-review` remediation tail. Choose how it
handles decisions:

- **`automatic` (default):** the existing fully automated behavior. It
  answers stage questions, records assumptions in each stage's own
  artifact, and links the full decision record at the close. Questions do
  not pause the run; genuine blockers do.
- **`interactive`:** the same orchestration, with request/report and plan
  questions brought to you, plus confirmation of the selected approach
  and the plan before execution, including remediation work. Each prompt
  has up to three concrete options with explanations and trade-offs,
  exactly one recommendation justified against the alternatives, and
  room for a custom answer or follow-up question. Answers are applied by
  the owning stage before the next question. Deferring an answer leaves
  the run awaiting you, not failed or silently approved.

Both modes commit locally, never publish to GitHub, push, or open a PR,
and preserve the same safety gates. Optional `max_subagents` defaults to
`3`; `review_iterations` defaults to `1`, and `0` skips the review tail.
It is a ceiling, not a target: additional cycles need a new material
finding, stated risk, or explicit request.
Resume with the reported full-path command, which includes the mode and
budgets. Omitting `mode` always means `automatic`, even on resume.
Interactive mode does not add per-phase checkpoints; use `dev-do`'s
`checkpoint_every` input in the unchanged hand-driven loop for those.

### Readiness, routing, and resumable evidence

Before commissioning authors, running tool-dependent planning probes,
or implementing, the loop checks only relevant prerequisites read-only:
checkout and owned/dirty paths, locally resolved tools and pin policy,
generated-path validity, platform capabilities, and permissions.
`readiness-blocked` is separate from code failure. Unchanged environment
failures earn no repeated attempt; tool installation, policy changes,
and generated-cache resets still need applicable authorization.

Intake freezes six short product-contract fields: deliverable, actors
and side-effect ownership, execution semantics, exact window/baseline,
preservation constraints, and limits/exclusions. Known answers are filled
directly; only material gaps need questions. Authors and judges use the
same revision. Changed goals append a dated delta naming superseded
decisions, rather than silently mixing scopes.
Standalone execution also compares the current settled source contract
with the plan before writes, recovery, or completion reuse; stale or
unknown identity returns to the owning intake/planning skill.

Settled maintenance uses its direct owner and focused checks. Bounded
implementation uses phases and one final independent review cycle by
default. Contested architecture or requested alternatives use isolated
authors and a judge. Explicit review depth takes precedence; routing
does not weaken the clean-index, ownership, phase-commit, or final gates.

Resume compares repository/slot/stage identity, baseline, source/decision
fingerprints, status, readiness, and known owner/task handle. It reuses
unchanged valid work and revises only affected sections. A delayed reply
or explanation request is not permission for duplicate authoring.
Changed code, dependencies, scope, platform, or permissions require a
targeted staleness assessment even when source hashes match.
Retired selections remain readable, but only a current owner-recorded
retirement permits source-only planning around historical approach files.
Invalidated final evidence resumes final verification alone, preserving
completed phases and commits; `Complete` by itself is not current proof.

Handoffs link durable evidence instead of replaying full ledgers.
Validation receipts bind commands/selectors, revision or relevant-input
fingerprint, tool/dependency versions, platform, time, results/skips,
and limitations. Valid same-input results can be reused; required final
and cross-platform gates remain. Local aggregate usage/timing is recorded
only where exposed by the host; missing clocks stay unknown. No cache
toggle, model switch, or measured savings is inferred from aggregates.
These inspection notes do not activate the separate owner-sealed
`handoff-v1` reference or grant publishing authority.
Bug reports use repository-relative paths and safe service IDs/routes.
Exact sensitive or outside locations stay in private diagnostics;
quoted evidence marks necessary redactions instead of leaking roots.

**Pilot targets, not proven savings:** use the next ten comparable tasks
to check readiness receipts before every edit, zero unchanged-input
environment retries or duplicate plan rewrites, and no increase in
reopened High findings or missing acceptance evidence. Compare median
input tokens and summed model duration (20% reduction target), and cache
writes (10% target), separately from true elapsed time. Missing telemetry
stays unknown. On the next three architecture tasks, verify the accepted
contract precedes alternatives and scope deltas retain their cause.
Narrow over-checking or restore review depth if quality regresses; never
remove preservation, authorization, or evidence to meet a target.

**Both `dev-pr-open` modes require complete, verified non-shallow
history.** A successful `git rev-parse --is-shallow-repository` result
of `false` and complete required history traversals are prerequisites.
Fetching only the base or resolving base/head OIDs does not establish
complete feature ancestry. A shallow or unverifiable checkout refuses,
even for an already-remote head or a re-run needing no new changelog
entry; branch mode is not a workaround. Supply a complete-history
checkout and re-invoke independently; the skill never repairs history.

`dev-pr-open` accepts a named slot only when its nonempty, normalized
`COMMIT` set exactly matches the captured branch work, apart from
receipt-proven publisher changelog commits that remain visible separately.
An empty or stale plan, or slot A on a branch containing A+B, refuses
before changelog edits or push. Slot mode is **not a subset selector**.
Choose a separate explicit branch-mode invocation and review all work,
or prepare a matching branch yourself; the skill never does that for you.

Given no slot, `dev-pr-open` publishes **every commit in the captured
range ahead of the default branch**, including merges, unmatched work,
and publisher commits, even if already pushed. It does not use an
upstream-tracking range. The preview, PR body, and report describe that
same inventory, with partial slot matches and trailer-only associations
labelled rather than presented as whole-plan provenance. Each distinct
bound issue gets its own closing reference.

`dev-issue` and `dev-pr-open` do nothing unless the GitHub integration is
enabled — see below.

## Documentation-only exploration

Use `dev-explore` to answer questions and produce documentation, without
changing application code or creating commits:

```text
dev-explore 3 md "Explain configuration precedence"
dev-explore 4 html "Document the import pipeline" palette: blue
dev-explore 4 html output: docs\import-guide mode: interactive
dev-explore C:\repo\scratch\1005-04
```

The required format is `markdown` (alias `md`) or `html`. A numeric slot
uses today's date; a full slot-directory path resumes another day's work.
Content is required only for a new slot. The default entry point is
`<slot>\output\README.md` or `<slot>\output\index.html`. An explicit
`output` must be a dedicated documentation directory, initially empty
or already owned by that exploration. Existing manual edits are protected.

The loop captures `request.md`, compares three documentation shapes in
`approaches.md`, records research in `sources.md`, plans pages in
`outline.md`, renders, and records independent review in `review.md`.
These are not implementation artifacts: exploration slots are kept
separate, carry no issue binding, and never call the publishing skills.
The request holds resumable state, decisions, budgets, and a file manifest.

**Automatic by default**, it resolves preferences as recorded assumptions
and keeps factual unknowns visible. `mode: interactive` asks focused
questions and confirms the approach and outline before rendering. Both
modes stop for missing access, unsafe writes, or unresolved blockers.
Omitting `mode` on resume means `automatic`, as with `dev-complete`.

| Option | Default | Purpose |
|-|-|-|
| `palette` | `green` | HTML presets: `green`, `blue`, `purple`, `amber`, `rose` |
| `max_subagents` | `3` | Concurrent children, from `1` to `8` |
| `max_total_subagents` | `8` | Total child invocations across resumes, from `1` to `32` |
| `review_iterations` | `1` | Fix-and-recheck cycles after the initial review, from `0` to `5` |
| `model_policy` | `inherit` | Use `AGENTS.md`, or select `uniform`, `tiered`, `role-based` (`role`), or `auto` for this run |
| `reasoning_model` | session configuration | Explicit child-model selection under `uniform` / `tiered` only |
| `mechanical_model` | recorded mechanical tier | Override discovery's model under `tiered` only |
| `role_assignments` | recorded role table | Role-to-selection mapping, including `default`, under `role-based` only |

Model overrides never change the already-running caller or rewrite
`AGENTS.md`. Unavailable models and incompatible options are rejected.
`review_iterations: 0` still records the initial review; it disables fixes,
not review. Capture, approach comparison, and rendering stay in-process.
Only sizeable, independent discovery work fans out, and one read-only
documentation reviewer per selected review model checks the result.
Budgets count every model invocation, retry, and recheck; a resume does
not reset them.

**HTML has a settled visual system:** a pale canvas, white rounded cards,
left navigation, generous typography, and a deep colored hero, paired
with charcoal surfaces and lighter accents in dark mode. Every page has
a labelled **System / Light / Dark** selector, with a persistent per-site
choice. Green is the default; the other presets change accents and hero
colors without changing semantic warnings. The starter lives alongside
the skill, so it does not depend on another repository.

Sites contain their content directly in HTML and use local assets and
relative links. No generator, server routes, runtime content fetch, CDN,
or install step is required. Without scripting, reading and navigation
still work and the theme follows the system. Theme selection remains
usable when storage is unavailable, with an explicit persistence warning.
Output is ready to serve statically, but **nothing is deployed**.

## Sub-agent roles and cost

The loop delegates, and delegation is what it spends. A single
`dev-complete` run dispatches one sub-agent per stage *on top of* each
stage's own fan-out, so the difference between a thoughtful default and a
careless one is large.

Three mechanisms keep it in check.

**Named roles.** `.agents/skills/dev-plan/references/roles/` holds eight
role briefs that `dev-setup` installs with the skills:

| Agent | Used by | Notable |
|-|-|-|
| `dev-approach-author` | `dev-approach` | Writes one approach, in isolation from its siblings |
| `dev-approach-judge` | `dev-approach` | **No edit tool** — it returns a verdict and cannot write one |
| `dev-eng-reviewer` | `dev-review` | Engineering pass; no edit tool |
| `dev-qa-reviewer` | `dev-review` | QA pass; no edit tool |
| `dev-change-reviewer` | `dev-review` | Both passes in one context, for a below-threshold scope; no edit tool |
| `dev-implementer` | `dev-do` | Writes a phase's code; never commits, stages, or edits the plan |
| `dev-stage-runner` | `dev-complete` | Runs one stage; full toolset |
| `dev-explore-reviewer` | `dev-explore` | Reviews answers, sources, and documentation delivery; no edit tool |

Each carries its own role brief, so dispatching it is shorter than
prompting a general-purpose agent into the same shape. Where the harness
supports it, a wrapper binds the role to a tool restriction, so the
read-only ones are enforced rather than asked nicely; where it does not,
the brief is handed by path and the dispatcher checks the working tree
before and after.

**Built-in slots for bounded work.** Skills name a slot — discovery,
command-run, critique, diff-review, general — and the harness adapter
names the agent that fills it. A built-in's default model never
overrides the selected policy.

### Harnesses

One repository is usually worked from more than one harness, and a slot
planned under one is routinely executed or reviewed under another. So
the skills are installed **once**, and each harness gets only what it
needs to find and dispatch them:

| Harness | Finds skills in | Installed for it | Named roles |
|-|-|-|-|
| Codex | `.agents/skills/` | nothing more | brief handed by path; access by prose |
| Claude Code | `.claude/skills/` only | a stub per skill, a wrapper per role | by name; `tools` enforced |
| Copilot CLI | `.agents/skills/` | a wrapper per role | by name; `tools` enforced |

A stub carries the skill's front matter and a pointer to the real file;
a wrapper carries the role's tool restriction and a pointer to its
brief. Neither holds instructions of its own, so there is nothing to
drift. Everything else that differs by harness — agent names for the
built-in slots, how a fresh context is guaranteed, what the model
control accepts — lives in one adapter per harness under
`dev-plan/references/`, and **each harness reviews its own adapter** in
a live session. The Claude Code and Codex adapters were verified that
way; the Copilot CLI adapter is carried over from the previous layout
and has not been re-verified.

**Four recorded policies.** Setup records the confirmed choice under
`### Subagent model policy` in the target's `AGENTS.md`:

| Policy | Model selection |
|-|-|
| `uniform` | Every child uses the spawning agent's model configuration. |
| `tiered` | Reasoning inherits; mechanical work uses the confirmed cheaper model. |
| `role-based` (`role`) | Specific task role, then engineering/documentation domain, then an explicit default. A role may distribute across a pool. **Default for new installs.** |
| `auto` | The harness chooses through its supported automatic-selection mechanism. |

For role-based configuration, describe assignments in natural language;
setup resolves model names against the available catalog and confirms
the resulting table. Assign orchestration, planning, judging, review,
engineering, documentation, discovery, or verification, leaving unused
roles out. Specify a default model, `inherit`, or `auto` for other work.
Model options must also be supported and confirmed. For example:

```markdown
| Setting | Value |
|-|-|
| Policy | role-based |
| Mechanical-tier model | n/a |

#### Role assignments

| Role | Selection |
|-|-|
| orchestration | <orchestrator-model> |
| planning | <planning-model> |
| judging | <planning-model> |
| review | <planning-model> |
| default | <other-work-model> |
```

Alternatively, assign `engineering` and `documentation` different
models, set `review` to `<engineering-model>, <documentation-model>`,
and set `default` to `auto` to let the harness choose for other work.
Review takes precedence over either domain. Both models independently
cover the complete required review: a small combined review needs two
invocations; separate engineering and QA tracks need four. They share
neither findings nor report ownership before synthesis. Existing
concurrency and total-child budgets still apply; insufficient budgets
require an explicit decision, not a dropped reviewer.

**A role can distribute across a pool.** `one of: <model>, <model>`
assigns each task to exactly one member, so independent work spreads
across models — and across providers with separate rate limits and
usage budgets. A bare list is the opposite and is review-only: every
listed model runs.

```markdown
| Role | Selection |
|-|-|
| engineering | one of: <provider>:<model>, <provider>:<other-model> |
| documentation | <provider>:<model> |
| review | <provider>:<model>, <provider>:<other-model> |
| default | inherit |

#### Providers

| Provider | Native harness | Dispatch from another harness |
|-|-|-|
| <provider> | <harness> | <mechanism, or `none`> |
```

This shape, filled with concrete models, is what setup proposes by
default. A task-scoped user assignment wins; a fix round, retry, or
resume stays with the member that did the work; unreachable members
drop out; the rest are balanced by assignments in the run. The choice
and its reason are recorded, and a resume reuses it instead of
balancing again. A pool never adds concurrency or budget, and never
runs one task twice to compare results.

**Selections are provider-qualified when a repository is worked from
more than one harness.** Each ID is spelled as its own provider's
catalog spells it, and the `Providers` table records how a harness
reaches a provider that is not its own. A model nobody can reach from
the current session blocks with an explanation — except a pool member,
which simply drops out, on the record.

The role describes the task, not its agent wrapper. A stage runner doing
planning uses planning's assignment. A review coordinator remains one
orchestration owner and dispatches the selected read-only reviewers.

`auto` is not shorthand for inheritance: omission of a model field is
valid only when the harness documents that omission requests automatic
selection. Unavailable models or unsupported capabilities block with an
explanation; skills never silently substitute. Configuration cannot
switch an already-running caller: launch orchestration and other
in-process owners with their assigned configuration, or follow the
reported relaunch requirement.

The shared resolution contract ships at
`.agents\skills\dev-plan\references\model-assignment.md`. Model IDs stay
in target configuration, never portable skills or agent front matter.
An absent or unreadable policy still means `uniform`; older two-row
uniform/tiered configurations remain valid, and refresh preserves
recorded choices unless a change is requested.

Two related controls: `max_subagents` (default 3) caps *concurrency*, not
total spend, and `dev-review` measures scope before dispatch. Below 5
changed files **and** 200 changed lines, one independent
`dev-change-reviewer` per selected model runs both passes; larger scopes
use separate Engineering and QA roles per model. The parent synthesizes,
not repeats, their investigations. Extra critiques and review cycles
need a stated reason.

## GitHub integration (opt-in)

**Off by default.** A repo whose `AGENTS.md` has no `## GitHub Integration`
section — which is every repo that predates this feature — behaves exactly
as it always has. So does a repo whose section says `Enabled: no`.

Turn it on when `dev-setup` asks. Everything it needs is then recorded in a
sentinel-delimited block in the target's `AGENTS.md`: the repository, the
label mapping, the changelog file and entry format, and whether PRs open as
drafts. Nothing about your repository lives in a skill.

When it is on:

- `dev-issue` publishes a `featurerequest.md` or `bugreport.md` as a GitHub
  issue and can refresh unchanged, tool-owned content using private
  ownership receipts. A finalized `plan.md` stays in a separate managed
  comment with its own receipt. It writes an `Issue` row into the slot's
  artifacts, which every later skill carries forward.
- `dev-do` adds an `Issue: #N` trailer to its phase commits.
- `dev-pr-open` requires verified non-shallow history, reconciles the
  complete branch range, prepares any missing changelog entries, and
  approves scope and PR content before pushing. A separately approved PR
  create/update references every bound issue in scope so merging closes
  them all.

Guardrails worth knowing: every GitHub write is confirmed in the moment,
`review.md` and `approach*.md` are **never** published, the recorded
repository is cross-checked against `origin` before any write, and
`dev-pr-open` refuses detached `HEAD` or the default branch. It validates
an existing PR's actual base/head repositories and branches **before**
changelog work or push. A wrong-base, wrong-head, or ambiguous PR is a
refusal, never an automatic retarget.

**Complete history is a hard prerequisite in both PR scope modes.**
The history probe must exit 0 and return the single value `false`.
Shallow, failed, unavailable, empty, or unexpected results refuse.
A base-only fetch and resolvable endpoint OIDs are insufficient. Every
shallow checkout refuses, even if its boundary appears outside the
range. No approval or switch to branch mode bypasses this gate; supply
a complete-history checkout and re-invoke independently. The skill
never deepens history or manipulates shallow metadata.

**Changelog approval covers the complete commit.** Before editing,
`dev-pr-open` enumerates the exact file or new fragment names. Tracked
targets must match HEAD in index and worktree; new targets must be
absent. Dirty tracked files, existing untracked content, ignored paths,
collisions, non-regular files, path escapes, and symlink/junction or
reparse-point ancestors refuse without stash, discard, adoption, or a
renamed workaround. Unrelated directory siblings remain untouched.

Every exact target is explicitly staged, including a new single-file
changelog and new fragments, never a whole directory. Approval shows
the entire staged patch, including new content, modes, deletions, and
formatting, plus the full message and trailers. The history gate repeats
immediately before pending evidence or the commit is written. Immediate
pre-commit rechecks and post-commit parent/tree/paths/message proof must
match that approval before push is possible. A declined approval or
interruption can leave staged drafts; a failed proof can leave a local
commit. Neither is automatically reset, unstaged, amended, or compensated.

Duplicate suppression reads anchors only from committed content at the
captured head, not dirty or untracked text. When all anchors are covered,
or the changelog setting is `none`, no new changelog commit is made.
Prior receipt-proven publisher commits still appear in the full range,
PR description, and report; they are excluded only from work attribution
and new-entry candidates. The history gate still applies with `none`,
all anchors covered, valid receipts, or an already-remote head whose
push would be a no-op.

**Issue ownership is whole-document, or refusal.** A binding or marker
identifies a candidate; it does not authorize replacement. An unchanged
issue proven tool-created by its receipt can be refreshed after approval
of the complete title/body diff. A seeded human issue or unproven legacy
issue refuses that refresh, even if it resembles the local source. Any
human title edit, paragraph, footer, marker, or whitespace change from the
saved baseline blocks the entire update. Human additions are preserved by
stopping, not by merging regions or offering adoption. Every bound `#N`
survives a refusal.

The separate plan comment follows the same provenance, exact-baseline,
approval, and verification rules. A marker alone, multiple marked
comments, or a missing or changed recorded comment causes refusal, never
a replacement or duplicate create. When neither a managed comment nor
its receipt exists, a separately approved new plan comment is allowed,
including on a seeded issue without adopting its title/body.

**Receipts are local operational evidence.** `dev-issue` writes version-1
UTF-8 JSON as `issue-<N>.json` and `plan-<N>.json` beneath the private
directory resolved by:

```powershell
git rev-parse --path-format=absolute --git-path devskills/dev-issue/
```

These are runtime writes in Git metadata, not tracked configuration or
new slot artifacts. Source binding and back-fill come before receipt
creation; only verified identity and exact approved content can establish
or advance ownership. Missing, corrupt, conflicting, or unsupported
receipts grant no overwrite authority. A failed receipt write retains
prior evidence and stops; it does not retry the remote write. Receipts do
not travel with a clone or push. Another machine or worktree, lost local
metadata, or a crash before recording can therefore prevent refresh.
Current remote content cannot be copied into a receipt to bypass refusal.

`dev-pr-open` owns separate version-1 UTF-8 JSON records named
`changelog-<parent-OID>-<tree-OID>.json` beneath:

```powershell
git rev-parse --path-format=absolute --git-path devskills/dev-pr-open/
```

These private runtime records add no setting or slot artifact. A
`pending` record is stored only after complete patch/message approval
and before the commit. Exact parent, tree, paths, message, repository,
and saved target/work/anchor evidence must verify before that same record
becomes `complete` with the commit OID. Atomic replacement preserves prior
evidence on failure and stops before push. An interrupted pending record
can complete only for one uniquely matching commit, never by subject,
and must repeat the history gate immediately before the recovery write.

PR receipts have the same local-only persistence limits as issue receipts.
Missing or invalid evidence never grants bookkeeping status; a receipt-less
changelog-looking commit remains visible work and cannot silently pass a
mismatching slot. Saved targets, rather than today's configuration, prove
earlier commits even when no new entry is needed. Failed recovery retains
evidence and stops; the next run still needs a clean index and targets.

**Approval is not a transaction.** The issue publisher checks the full
baseline, freezes the approved payload, and re-fetches immediately before
writing. It verifies identity/content afterward before advancing a
receipt. Observed drift invalidates approval; uncertain writes or
mismatched read-back stop without a blind retry. A final read/write race
remains: even a matching read-back cannot prove that an intervening human
edit was never lost.

The PR publisher revalidates the repository, current branch, head,
freshly fetched base, and existing PR identity before the first changelog
edit and again before push. Every snapshot revalidation repeats the
history gate after its base fetch, including the PR-write checks below.
Shallow or unverifiable history invalidates authorization even when
endpoint OIDs are unchanged; a truncated list cannot be reported as
verified. A refusal reports prior effects without claiming rollback or
recapturing a smaller range.

After the one verified changelog advance, approval covers the complete
range, exact PR content, and proposed push.
The push pins that approved head OID to the captured current branch with
an ordinary non-force refspec; it does not configure an upstream.
Pushing can already update an existing PR, so content review comes first.
The later PR write needs separate approval, remote head/base and identity
revalidation immediately before it, and exact identity/content read-back.
Drift, a new or vanished PR, or an uncertain result stops without a
second PR or automatic repair. These checks do not eliminate the final
read/write race or make Git and GitHub one atomic transaction.
