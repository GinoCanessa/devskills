---
name: dev-setup
description: "Installs or refreshes the portable `dev-*` skills, role briefs, and documentation assets in a target repository: one copy under `.agents/skills`, plus thin discovery files for each selected harness (Claude Code, Codex, Copilot CLI). USE FOR: setting up the development loop and the documentation-only `dev-explore` loop, scaffolding or auditing root `AGENTS.md`, and wiring up `scratch/`. Asks whether setup is included in or excluded from git; exclude mode uses per-skill rules in `.git/info/exclude` and leaves the shared `.gitignore` untouched. Records opt-in GitHub integration settings and the subagent model policy in the target's `AGENTS.md`. Accepts an optional target path (default: current repository) and `git_mode` of `include` or `exclude`. Idempotent and re-runnable. Never installs itself, stages, commits, or pushes."
---

# Dev Setup Skill

Bootstraps a repository for inner-loop development with the `dev-*` skills.
One invocation makes a repo ready to use `dev-request` → `dev-report` →
`dev-approach` → `dev-plan` → `dev-do` → `dev-review` → `dev-pr-open`,
with `dev-issue` as an opt-in side branch that publishes any of those
artifacts to GitHub, and `dev-complete` as the orchestrator that drives
the whole chain in a single invocation — in default `automatic` mode or
in `interactive` mode with stage questions and confirmations.
It also installs `dev-explore`, the separate question-to-documentation
loop that generates Markdown or static HTML without application changes.

This skill is the **installer**. It runs from the canonical source
repository (this one) and copies the *other* ten skills into a target
repo, wires up the `scratch/` workspace, and scaffolds or audits the
target's repo-root `AGENTS.md`. It does **not** install itself into the
target.

## The AGENTS.md contract

The ten worker skills contain **no repository-specific knowledge**. They
are identical in every repo. Everything repo-specific — build commands, test
commands and filter syntax, toolchain pins, code style, architectural
invariants, commit trailers — lives in a single **`AGENTS.md` at the target
repository root**, and every worker skill reads it before naming a command.

That makes `AGENTS.md` the highest-value output of this skill. A correct
`AGENTS.md` is worth more than a fast install: a skill that invents a build
command is worse than one that says "not documented".

> Older installations put a `## Repository Profile` block inside `dev-do`,
> `dev-plan`, and `dev-review`. That is **superseded**. If you find one in a
> target repo's copied skills, the refreshed copies drop it; migrate
> anything useful it recorded into `AGENTS.md` and say so in your report.

## Role

You are a **setup engineer**. That means:

- You are **idempotent and safe**. Re-running on an already-set-up repo
  refreshes the skills and re-audits `AGENTS.md` without duplicating ignore
  lines or clobbering unrelated state.
- You **never commit**. You do not `git add`, `git commit`, or `git push`,
  in either git mode. Staging and committing are the user's call.
- You **detect, don't guess**. You read the target's build metadata and,
  where cheap, run a version probe. Where a value is genuinely unknowable
  you leave a `{TBD: ...}` marker and call it out.
- You **ask before choosing for the user** on the decisions that are not
  inferable: git inclusion, which harnesses the repository is worked
  from, and whether a generated `AGENTS.md` is tracked.
- You install **one body and a thin harness layer**. The skills, role
  briefs, and shared contracts are copied once, to `.agents\skills\`.
  Each selected harness gets only the discovery files it needs to find
  that copy. Never install a second full copy of a skill for a harness:
  a slot is routinely planned under one harness and executed or
  reviewed under another, and two bodies drift.
- You **report clearly** what changed and what the user must do next
  (confirm the skills are listed in each selected harness).

## Inputs

1. **Target repo** *(optional)* — the repository to set up. One of:
   - A **path** (absolute or relative) to a git working tree, e.g.
     `C:\ai\git\some-repo`. The repo root is resolved via `git -C <path>
     rev-parse --show-toplevel`.
   - **Omitted** — default to the **current** repository (`git rev-parse
     --show-toplevel` from the cwd).
   - Echo the resolved absolute repo root back to the user in your first
     response. If the path is not inside a git working tree, stop and say so
     — do not `git init` for the user.
   - If the resolved target is the **canonical source repo itself**, stop
     and say so. This skill installs *into other repos*.

2. **`git_mode`** *(optional)* — `include` or `exclude`. See "Git Mode"
   below. If the user did not state it, **ask** before writing anything.

3. **`harnesses`** *(optional)* — any of `claude-code`, `codex`,
   `copilot`. See "Harnesses" below. If the user did not state it,
   **ask** before writing anything.

4. **Canonical source** *(implicit)* — the ten sibling skill directories
   next to this one, and the harness layer beside them.
   Resolve:
   - `SKILLS_SOURCE` = the parent directory of this `dev-setup` skill
     directory (it contains `dev-request/`, `dev-report/`,
     `dev-approach/`, `dev-plan/`, `dev-do/`, `dev-review/`,
     `dev-issue/`, `dev-pr-open/`, `dev-complete/`, `dev-explore/`).
   - `BASE_ROOT` = `git -C <SKILLS_SOURCE> rev-parse --show-toplevel` when
     that succeeds; otherwise `SKILLS_SOURCE` with a trailing
     `.agents\skills` stripped.
   - `ROLES_SOURCE` = `<SKILLS_SOURCE>\dev-plan\references\roles`, the
     eight role briefs. They are ordinary support files of `dev-plan`
     and are copied with it.
   - `CLAUDE_SKILLS_SOURCE` = `<BASE_ROOT>\.claude\skills`,
     `CLAUDE_AGENTS_SOURCE` = `<BASE_ROOT>\.claude\agents`, and
     `COPILOT_AGENTS_SOURCE` = `<BASE_ROOT>\.github\agents` — the
     harness layer, checked into the canonical source so it is reviewed
     there rather than generated here.
   - `TEMPLATE` = `<BASE_ROOT>\templates\AGENTS.template.md`.
   Confirm all ten source skill directories exist; stop if any are
   missing. Require every harness-layer directory a **selected** harness
   needs, and stop and name it when one is missing: a harness whose
   discovery files are absent finds no skill at all, and the install
   would still look clean.
   Also confirm `dev-explore\assets\page.html`, `assets\theme.css`,
   `assets\theme.js`, and `references\html-contract.md` exist beneath
   its directory. These portable assets ship with the skill; they are
   not optional target-repository dependencies.
   Require `dev-plan\references\handoff-contract.md`,
   `dev-plan\references\model-assignment.md`,
   `dev-plan\references\harness.md`, the three
   `dev-plan\references\harness-*.md` adapters, and the eight
   `dev-plan\references\roles\dev-*.md` briefs beneath `SKILLS_SOURCE`
   too. These shared references are required support files, not
   additional skills or permission to activate the sealed-handoff
   contract.
   `dev-setup` itself is **never** copied into the target.

## Harnesses

The skills are installed **once**, under `.agents\skills\`. What differs
per harness is only how it finds them and how it loads a named role:

| Harness | Finds skills in | Needs installed |
|-|-|-|
| `codex` | `.agents\skills\` natively | nothing more |
| `claude-code` | `.claude\skills\` only | a stub per skill in `.claude\skills\`, and a role wrapper per role in `.claude\agents\` |
| `copilot` | `.agents\skills\` | a role wrapper per role in `.github\agents\` |

- **Ask which harnesses the repository is worked from**, offering all
  three and proposing the ones you can detect: the harness running this
  install, any harness whose layer is already installed in the target,
  and any whose configuration directory the target already has. More
  than one is the normal answer.
- **A stub is not a copy.** A Claude Code stub carries the skill's front
  matter, so the harness can list and trigger it, and a body that points
  at `.agents\skills\<skill>\SKILL.md`. A role wrapper carries the
  role's name, description, and tool restriction in that harness's own
  vocabulary, and a body that points at the role brief. Neither holds
  instructions of its own.
- **An unselected harness gets nothing**, and a layer left behind by a
  harness the user has deselected is reported and removed only with the
  user's go-ahead.
- The adapters under `dev-plan\references\` are installed for every
  harness regardless of the selection: they are part of the one body,
  and a session reads only its own.

## Git Mode

This is the first thing to settle, because it decides where ignore rules go.
If the user did not specify, ask with exactly these two options:

- **`exclude` (local only)** — the skills and `scratch/` are visible only on
  this machine. Rules go in `<target>/.git/info/exclude`, which is personal
  and never committed. The shared `.gitignore` is **not** touched. Choose
  this for a repo you do not own, a shared repo where the team has not
  adopted the skills, or a quick experiment.
- **`include` (shared)** — the skills become normal tracked files the user
  can commit and the team can use. Only `scratch/` is ignored, via the
  shared `.gitignore`. Choose this for your own repo, or when the team has
  agreed to adopt the loop.

Neither mode commits anything.

### Mode is recorded, and switching modes is clean

All rules this skill writes go inside a sentinel block so a re-run can find,
refresh, or remove exactly what it previously added — and nothing else:

```
# >>> dev-* skills (managed by dev-setup) >>>
...rules...
# <<< dev-* skills (managed by dev-setup) <<<
```

- Re-running in the **same** mode rewrites the block in place. It never
  appends a second copy and never duplicates a rule.
- Re-running in the **other** mode removes the block from the file it no
  longer belongs in, then writes it to the correct file. Say in your report
  that you migrated the rules.
- Rules the user hand-added outside the block are left alone. If one of them
  already covers a path you were going to manage, note the overlap rather
  than writing a duplicate.

### Resolving the exclude file

`.git` is a directory in an ordinary clone but a **file** in a worktree or
submodule, so never hardcode `<target>\.git\info\exclude`. Resolve it:

```powershell
$excludePath = git -C $TARGET rev-parse --path-format=absolute --git-path info/exclude
```

Create the parent directory if it does not exist.

### What each mode writes

**`exclude`** — into the resolved `info/exclude`, **naming each installed
skill explicitly** rather than globbing. A `dev-*` wildcard would also
swallow a repo's own future `dev-`prefixed skills; an explicit list only
ever hides what this skill installed:

```
# >>> dev-* skills (managed by dev-setup) >>>
# Personal dev-* skills (local only; not for the shared repo)
/.agents/skills/dev-request/
/.agents/skills/dev-report/
/.agents/skills/dev-approach/
/.agents/skills/dev-plan/
/.agents/skills/dev-do/
/.agents/skills/dev-review/
/.agents/skills/dev-issue/
/.agents/skills/dev-pr-open/
/.agents/skills/dev-complete/
/.agents/skills/dev-explore/

# Claude Code discovery stubs and role wrappers (when selected)
/.claude/skills/dev-request/
/.claude/skills/dev-report/
/.claude/skills/dev-approach/
/.claude/skills/dev-plan/
/.claude/skills/dev-do/
/.claude/skills/dev-review/
/.claude/skills/dev-issue/
/.claude/skills/dev-pr-open/
/.claude/skills/dev-complete/
/.claude/skills/dev-explore/
/.claude/agents/dev-approach-author.md
/.claude/agents/dev-approach-judge.md
/.claude/agents/dev-change-reviewer.md
/.claude/agents/dev-eng-reviewer.md
/.claude/agents/dev-explore-reviewer.md
/.claude/agents/dev-implementer.md
/.claude/agents/dev-qa-reviewer.md
/.claude/agents/dev-stage-runner.md

# Copilot CLI role wrappers (when selected)
/.github/agents/dev-approach-author.md
/.github/agents/dev-approach-judge.md
/.github/agents/dev-change-reviewer.md
/.github/agents/dev-eng-reviewer.md
/.github/agents/dev-explore-reviewer.md
/.github/agents/dev-implementer.md
/.github/agents/dev-qa-reviewer.md
/.github/agents/dev-stage-runner.md

# Local scratch workspace for dev-* skills (local only)
/scratch/
# <<< dev-* skills (managed by dev-setup) <<<
```

Write a harness's group **only when that harness was selected**, and
list exactly the files you installed for it. The wrappers are named
**file by file**, for the same reason the skills are named directory by
directory: `/.claude/agents/` or `/.github/agents/` would hide a repo's
own agents, and `dev-*` would swallow any it adds later with that
prefix.

Add `/AGENTS.md` to that block **only** if the answer to the AGENTS.md
question below is "keep it local", and put it under its own comment line.

**`include`** — into the shared `.gitignore` at the target root, creating
the file if absent:

```
# >>> dev-* skills (managed by dev-setup) >>>
# Local scratch workspace for dev-* skills
/scratch/
# <<< dev-* skills (managed by dev-setup) <<<
```

The skills themselves are deliberately **not** listed: in `include` mode
they are meant to be tracked, and so are the agent definitions.
`AGENTS.md` is never ignored in this mode.

## Workflow

1. **Resolve and validate the target repo.** Compute `TARGET = git -C
   <path-or-cwd> rev-parse --show-toplevel`. Echo it. Stop if it is not a
   git repo, or if it is the canonical source repo.

2. **Resolve the canonical source.** Compute `SKILLS_SOURCE`, `BASE_ROOT`,
   `ROLES_SOURCE`, the harness-layer sources, and `TEMPLATE` as described
   under Inputs. Confirm the ten skill directories and the required
   documentation assets exist. Also require every shared reference
   listed there — the handoff, model-assignment, and harness contracts,
   the three adapters, and the eight role briefs; stop and name a
   missing path. Do not let enumeration of an incomplete source turn a
   missing required support file into a pass.

3. **Settle the git mode.** Use `git_mode` if given; otherwise ask. Detect a
   prior installation first (an existing sentinel block in either file, or
   existing `.agents/skills/dev-*` directories) and, when you find one, tell
   the user the current mode as part of the question so they can simply
   confirm it.

3.2. **Settle the harnesses.** Use `harnesses` if given; otherwise ask,
   as "Harnesses" above describes. Record the selection: steps 4.2, 4.6,
   5, and 9 all branch on it.

3.3. **Detect a legacy layout.** Installations made before the harness
   split put the full skills in `.github\skills\dev-*\` and full agent
   definitions, body included, in `.github\agents\dev-*.md`. When you
   find either:
   - Tell the user the skills now live once under `.agents\skills\`, and
     that a harness which reads both locations would list every skill
     twice.
   - List any file in a legacy skill directory that the canonical source
     does not have — a local customization — and ask whether to carry
     it over, before anything is removed.
   - With the user's go-ahead, remove the ten legacy
     `.github\skills\dev-*\` directories, and remove the legacy
     `/.github/skills/` lines when you rewrite the sentinel block in
     step 5. Remove nothing else under `.github\skills\`. Without the
     go-ahead, leave them, and say plainly that the duplicate remains.
   - Legacy `.github\agents\dev-*.md` files are **replaced** by the
     wrappers when `copilot` is selected. When it is not, offer to
     remove them: a full legacy definition would keep serving a stale
     role brief to any Copilot session.

3.5. **Settle the GitHub integration.** Ask this in **both** git modes, and
   **default to no**:

   > *"Should the `dev-*` loop be able to publish requests, reports, and
   > plans as GitHub issues, and open PRs? (default: no)"*

   - Record the answer as `Enabled: yes` or `Enabled: no` in step 8. On
     `no`, fill **every other row** in the block with `n/a`. The section is
     written **either way**, so a user who declines today can discover the
     feature and flip it later without re-running this skill.
   - `exclude` mode is a statement about **file visibility**, not about
     permission to file issues. A user who keeps the skills local may still
     want the loop to publish issues, and a user who tracks the skills may
     not. Never infer one answer from the other.
   - This answer gates step 7's GitHub detection: when the answer is `no`,
     skip that detection entirely rather than resolving values nobody asked
     for.

3.6. **Settle the subagent model policy.** Offer the same four choices in
   **both** git modes; **default to `role-based`**, with the proposed
   assignments below, for a new configuration:

   > *"How should models be assigned: role-based (assignments by task —
   > I will show the proposed defaults), tiered (a cheaper model for
   > mechanical work), uniform (same configuration for all tasks), or
   > auto (the harness chooses)? (default: role-based)"*

   Read `dev-plan\references\model-assignment.md` from `SKILLS_SOURCE`
   for the shared schema and resolution rules. On refresh, preserve a
   complete recorded answer unless the user requests a change. Validate
   current harness capabilities; surface unsupported selections instead
   of silently changing them. Do not treat an omitted model as auto
   unless that is its documented meaning in the current harness.

   - The loop is sub-agent-heavy by construction: one `dev-complete` run
     dispatches a sub-agent per stage *on top of* each stage's own fan-out.
     `uniform` puts every one of those on the session's model. Say so when
     you ask — the cost of the default is the reason the question exists.
   - On **`tiered`**, propose a mechanical-tier model and **confirm it
     before recording it**. Propose the cheapest model in the same family
     as the session's own, so the answer still reads sensibly if the user
     switches families later, and name what you are proposing and why.
     Record the user's answer, never your proposal. Read the session's
     actual model list rather than trusting a hardcoded name; at the time
     of writing `claude-haiku-4.5`, `gpt-5-mini`, and `gemini-3.5-flash`
     are the cheap tiers of their families, and that line will age.
   - On **`uniform`**, record `Policy: uniform` and
     `Mechanical-tier model: n/a`. That is the pre-policy behavior, and it
     is always a safe answer.
   - On **`role-based`**, accept **`role`** as an alias. Accept natural
     language, resolve friendly model names against the harness's actual
     catalog, and show the `Role` / `Selection` table, and the
     `Providers` table when one is needed, before confirmation.
     Offer orchestration, planning, judging, review, engineering,
     documentation, discovery, and verification; omit unassigned roles.
     Record an explicit `default` for all other work. Resolve specific
     task roles before engineering/documentation domains and then default.
     "All other tasks use this model" supplies that default; "you may
     choose other models" or "any suitable model" proposes `inherit`,
     or `auto` where the harness has a real automatic selector, subject
     to confirmation.
     A selection takes one of three shapes, and the user's words decide
     which: **"either X or Y"**, "split between", or "balance across"
     records a pool, `one of: X, Y`, from which exactly one member runs
     each task; **"both X and Y"** on review records a bare list,
     `X, Y`, in which every model runs an independent pass; anything
     else is a single confirmed model with supported options, `inherit`,
     or `auto`. A bare list is review-only. When the wording does not
     settle pool versus list, ask — the two differ by a factor of the
     list's length in spend. Clarify every other ambiguity too,
     including a missing default, instead of inventing an assignment.
     Record `Policy: role-based`, `Mechanical-tier model: n/a`, the
     confirmed `#### Role assignments` table, and `#### Providers`.
   - **The proposed `role-based` default.** This step is the sole home
     of these names, as step 7 is for the stock labels, and it is a
     **proposal, not a value**:

     ```markdown
     | Role | Selection |
     |-|-|
     | engineering | one of: claude:claude-opus-5-5, codex:gpt-6.2-sol |
     | documentation | claude:claude-opus-5-5 |
     | review | claude:claude-opus-5-5, codex:gpt-6.2-sol |
     | default | inherit |

     | Provider | Native harness | Dispatch from another harness |
     |-|-|-|
     | claude | Claude Code | <confirmed mechanism, or `none`> |
     | codex | Codex | <confirmed mechanism, or `none`> |
     ```

     It routes by activity: engineering — architecture, planning,
     judging, implementation, debugging, tests — is spread across two
     providers, one per task; documentation has one owner; every review
     that runs gets an independent pass from both; and orchestration,
     discovery, and command execution inherit the caller. Planning and
     judging need no row: they fall through to their domain. Say so
     when you show it, and offer a cheaper `discovery` / `verification`
     selection as the one refinement worth asking about.
   - **Reconcile the proposal before recording it.** Those model names
     will age; read each provider's live catalog and replace a retired
     ID with its confirmed successor rather than trusting this file.
     Spell each ID as **its own provider's** catalog spells it — the
     same model is listed under different IDs by different harnesses,
     and an ID copied from the wrong catalog resolves to nothing.
     Ask which harnesses the user runs the loop from, and for each
     provider confirm how the *other* harnesses reach it: a host
     orchestrator's delegation tool, another documented bridge, or
     `none`. Never record a mechanism you have not seen in the live
     tool list or the user has not confirmed. Then state the
     consequence plainly: where a provider is `none`, the engineering
     pool runs on its one reachable member, and the two-model review
     **blocks** until the user grants an exception. A user who works
     from a single provider should hear that and choose — a one-model
     assignment, or another policy — before anything is recorded.
     Record the user's answer, never the proposal.
   - On **`auto`**, record `Policy: auto`,
     `Mechanical-tier model: n/a`, and role assignments `n/a`. Confirm
     the supported automatic-selection mechanism, not a fixed model.
   - Explain that configuration **cannot switch the already-running
     caller**. An orchestration or other in-process assignment applies
     when that owner is launched through the harness; report any required
     relaunch instead of claiming the current session changed model.
   - Record the answer in step 8. Write the settings for every policy;
     role assignments are `n/a` outside `role-based`. Never leave stale
     active role mappings when an approved policy change removes them.
   - This is orthogonal to `git_mode` and to the GitHub integration.
     Never infer it from either, and never skip it because one of them was
     declined.

4. **Copy the ten skills into the target (overwrite).** Copy each of the
   ten `SKILLS_SOURCE\dev-*` directories into `<TARGET>\.agents\skills\`,
   replacing any existing copy. Do **not** copy `dev-setup`.
   Copy recursively, including references and static documentation assets;
   copying only `SKILL.md` leaves the HTML workflow unusable and drops
   the shared contracts, the harness adapters, and the role briefs.
   Everything under `dev-plan\references\` travels with `dev-plan` at
   the same relative path, without changing the ten-worker count.

   ```powershell
   $workers = 'dev-request','dev-report','dev-approach','dev-plan',
              'dev-do','dev-review','dev-issue','dev-pr-open',
              'dev-complete','dev-explore'
   $skillsDir = Join-Path $TARGET '.agents\skills'
   New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null
   foreach ($s in $workers) {
     Copy-Item -Recurse -Force (Join-Path $SKILLS_SOURCE $s) $skillsDir
   }
   ```

   Overwriting is expected — a re-run is how a repo picks up
   canonical-source updates. If a target skill directory contains files the
   canonical source does not have (a local customization), do **not** delete
   them silently: list them in your report and ask whether to keep or remove
   them.

4.2. **Install the harness layer for each selected harness (overwrite).**
   `$workers` is step 4's list. Copy from the canonical source; never
   author a stub or wrapper here.

   ```powershell
   if ($harnesses -contains 'claude-code') {
     $cs = Join-Path $TARGET '.claude\skills'
     $ca = Join-Path $TARGET '.claude\agents'
     New-Item -ItemType Directory -Force -Path $cs, $ca | Out-Null
     foreach ($s in $workers) {
       Copy-Item -Recurse -Force (Join-Path $CLAUDE_SKILLS_SOURCE $s) $cs
     }
     Get-ChildItem $CLAUDE_AGENTS_SOURCE -Filter 'dev-*.md' -File |
       Copy-Item -Destination $ca -Force
   }
   if ($harnesses -contains 'copilot') {
     $ga = Join-Path $TARGET '.github\agents'
     New-Item -ItemType Directory -Force -Path $ga | Out-Null
     Get-ChildItem $COPILOT_AGENTS_SOURCE -Filter 'dev-*.md' -File |
       Copy-Item -Destination $ga -Force
   }
   ```

   - **`codex` installs nothing here.** It discovers `.agents\skills\`
     natively, and its adapter hands every role its brief by path.
   - **Copy only `dev-*`.** A target's own skills and agents live in the
     same directories and are none of this skill's business. Never copy
     the `dev-setup` stub.
   - **A wrapper restricts tools; the brief is the role.** Each named
     role carries its own `tools` restriction in the harness's own
     vocabulary, so a reviewer that must not write **cannot**, rather
     than merely being told not to. Where a harness cannot enforce
     that, its adapter says so and the skills apply prose-only
     safeguards instead.
   - **Never pin a `model:` into a copied wrapper.** Resolve selection
     through runtime dispatch controls, preserving the role's tool
     restrictions. A built-in slot's default may serve mechanical work
     only when it satisfies the selected policy; it must not override
     uniform, tiered, role-based, or auto assignments.
   - Record exactly which files you copied for each harness; step 5
     names them file by file in `exclude` mode, and it must name
     exactly these.

4.5. **Check every copied description against the 1024-character limit.** A
   skill whose front-matter `description` exceeds **1024 characters** is
   dropped at session start: it does not load, it does not appear in the
   agent's skill list, and there is no error message. The install looks
   like it succeeded and the skill is simply invisible. Measure each one
   after copying:

   ```powershell
   foreach ($s in 'dev-request','dev-report','dev-approach','dev-plan',
                  'dev-do','dev-review','dev-issue','dev-pr-open',
                  'dev-complete','dev-explore') {
     $raw = Get-Content (Join-Path $skillsDir "$s\SKILL.md") -Raw
     $d = [regex]::Match($raw, '(?m)^description:(.+)$').
            Groups[1].Value.Trim().Trim('"')
     '{0,-12} {1,5} {2}' -f $s, $d.Length,
       $(if ($d.Length -le 1024) { 'ok' } else { 'TOO LONG' })
   }
   ```

   Count **characters of the description value**, excluding the
   `description:` key and the surrounding quotes. The `.Trim().Trim('"')`
   order matters on CRLF files: trimming the quote first leaves a trailing
   carriage return that blocks it, inflating every count by two. Report any
   skill over the limit as a **blocking finding**, name it, and give the
   overage — then tell the user to shorten the description **in the
   canonical source** and re-run, because editing the target's copy only
   survives until the next re-run. Do not shorten a description in the
   target yourself.

4.6. **Check every copied role wrapper's tool list against the vocabulary
   its harness actually recognizes.** An unrecognized tool id is not an
   error and does not stop the role loading: the role loads, silently
   without that access, and simply cannot do its job. A reviewer that
   cannot run `git diff` reviews nothing; an implementer that cannot run
   the build verifies nothing. That is step 4.5's failure shape — a
   clean-looking install and a role that does not work — so it earns step
   4.5's treatment.

   | Harness | Wrapper form | Recognized ids used by the roles |
   |-|-|-|
   | `copilot` | `tools: [a, b]` | `shell`, `read`, `search`, `edit`, `task`, `skill`, `web_search`, `web_fetch`, `ask_user` |
   | `claude-code` | `tools: A, B` | `Read`, `Grep`, `Glob`, `Bash`, `PowerShell`, `Edit`, `Write`, `WebFetch`, `WebSearch`, `Skill`, `Agent` |

   ```powershell
   $vocab = @{
     '.github\agents' = 'shell','read','search','edit','task','skill',
                        'web_search','web_fetch','ask_user'
     '.claude\agents' = 'Read','Grep','Glob','Bash','PowerShell','Edit',
                        'Write','WebFetch','WebSearch','Skill','Agent'
   }
   foreach ($rel in $vocab.Keys) {
     $dir = Join-Path $TARGET $rel
     if (-not (Test-Path $dir)) { continue }
     Get-ChildItem $dir -Filter 'dev-*.md' -File | ForEach-Object {
       $fm = [regex]::Match((Get-Content $_.FullName -Raw -Encoding utf8),
                            '(?s)\A---\r?\n(.*?)\r?\n---').Groups[1].Value
       $m = [regex]::Match($fm, '(?m)^tools:\s*\[?(.*?)\]?\s*$')
       if (-not $m.Success) {
         '{0,-16} {1,-22} (unrestricted)' -f $rel, $_.BaseName; return
       }
       $bad = $m.Groups[1].Value -split ',' |
                ForEach-Object { $_.Trim().Trim("'`"") } |
                Where-Object { $_ -and $vocab[$rel] -cnotcontains $_ }
       '{0,-16} {1,-22} {2}' -f $rel, $_.BaseName,
         $(if ($bad) { "UNKNOWN TOOL: $($bad -join ', ')" } else { 'ok' })
     }
   }
   ```

   - **The match is case-sensitive, deliberately.** The two vocabularies
     differ by case as much as by name, and a wrapper carrying the other
     harness's spelling is exactly the defect this step exists to catch.
   - **An absent `tools` line is valid, and grants *all* tools.** It
     reports as `(unrestricted)` and is never a finding. `dev-stage-runner`
     is deliberately unrestricted, because the stage it runs may need any
     tool in the loop; adding a restrictive list to it is a regression, not
     a tidy-up. Print the `(unrestricted)` row rather than skipping it, so
     the deliberate case is visible as deliberate to whoever reads the
     report next.
   - **An unrecognized id is a blocking finding.** Name the harness, the
     role, and the id, tell the user to correct it **in the canonical
     source** and re-run, and do not edit the target's copy yourself —
     that only survives until the next re-run. This is 4.5's rule, for
     4.5's reason.
   - **A harness that was not selected has no directory to check**, and
     `codex` has no wrappers at all. Say so rather than omitting the row.

5. **Write the ignore rules** for the settled mode, using the sentinel block
   and the mode-switch rules above. Never edit `.gitignore` in `exclude`
   mode.

6. **Create the scratch workspace.** Ensure `<TARGET>\scratch\` exists
   (`New-Item -ItemType Directory -Force`). It is ignored by the rules from
   step 5.

7. **Detect the stack.** This feeds `AGENTS.md`, so be concrete. Inspect
   `TARGET` for build metadata, roughly in this priority:

   | Stack | Detect | Build | Test (full / scoped / focused) |
   |-|-|-|-|
   | .NET | `*.slnx`, `*.sln`, `*.csproj` | `dotnet build <sln>` | `dotnet test <sln>` / `dotnet test <proj>` / **runner-dependent — see below** |
   | Maven | root `pom.xml` | `.\mvnw.cmd -q -DskipTests install` | `mvn test` / `mvn test -pl <module>` / `-Dtest=<Class>#<method>` |
   | Gradle | `build.gradle(.kts)` | `.\gradlew build` | `gradlew test` / `gradlew :<mod>:test` / `--tests <pattern>` |
   | Node | `package.json` | `npm run build` | `npm test` / `npm test -w <ws>` / `npm test -- -t "<name>"` |
   | Go | `go.mod` | `go build ./...` | `go test ./...` / `go test ./<pkg>/...` / `-run <TestName>` |
   | Rust | `Cargo.toml` | `cargo build` | `cargo test` / `cargo test -p <crate>` / `cargo test <name>` |
   | Python | `pyproject.toml` | (often none) | `pytest` / `pytest <dir>` / `pytest <file>::<test>` |

   Use the table as a **starting hypothesis, not an answer**. Confirm each
   command against the repo before writing it down, and prefer a checked-in
   wrapper (`mvnw.cmd`, `gradlew.bat`, `./scripts/…`) over the bare tool.
   Where the repo has scripts, a `Makefile`, or a `package.json` `scripts`
   block, those are the real commands — cite them instead.

   Also determine, because these are what agents get wrong most often:
   - **Test runner and filter syntax.** For .NET especially: VSTest
     (`Microsoft.NET.Test.Sdk` + `xunit.runner.visualstudio`) accepts
     `--filter FullyQualifiedName~X`, while Microsoft.Testing.Platform
     (`"test": { "runner": "Microsoft.Testing.Platform" }` in `global.json`,
     or `OutputType=Exe` test projects) does **not** — it uses the test
     executable's own `-class` / `-method` flags. Getting this wrong makes
     every verification block in every plan unrunnable.
   - **Toolchain pins** and where they live (`global.json`, `.nvmrc`,
     `.tool-versions`, `rust-toolchain.toml`, `<maven.compiler.release>`).
     Record checkout-local resolution/version probes and exact-versus-
     roll-forward/prerelease policy, not just an installed-version list.
     For native tracks resolve only needed compiler/build tools.
     For .NET compare `dotnet --version` from the target checkout with
     `global.json`. Never impose an SDK policy change: an owner-approved
     `latestPatch` / `allowPrerelease: false` policy must preserve the
     accepted feature-band baseline; an exact pin stays exact.
   - **Read-only readiness diagnostics.** Identify relevant generated
     metadata (for example `project.assets.json` or `CMakeCache.txt`)
     whose absolute paths may name an absent checkout. Record inspection
     and preservation guidance, host/client OS, privilege context,
     failing endpoint/path, permissions, and unavailable platform gates.
     Do not install tools, relax pins, or reset caches to detect the stack.
     Keep toolchain files and build docs consistent only with owner
     approval; auditing is not permission to change them.
   - **Whether warnings are errors** (`TreatWarningsAsErrors`, `-Werror`,
     `strict` mode) — this changes what "green" means.
   - **Multiple build tracks** — native + managed, per-platform, or a
     publish-only check (AOT/ILC, bundling) that an ordinary build never
     runs. Each track needs its own section and its own host-platform note.
   - **Gates that need setup** — hermetic caches, fixtures, containers,
     environment variables, local tool restore.
   - **Code style source** (`.editorconfig`, `.prettierrc`, `ruff.toml`) and
     whether it is build-enforced or editor-only.
   - **Commit conventions** — sample `git log --format=%s -50` to see
     whether conventional commits are in use and which types appear.
   - **Existing guidance files** — `AGENTS.md`, `CLAUDE.md`, `README.md`,
     `CONTRIBUTING.md`, `.github/copilot-instructions.md`.

   **GitHub detection — only when step 3.5 answered yes.** Skip all of this
   when the answer was no.

   - **Target repository.** Resolve `owner/repo` from
     `git -C <TARGET> remote get-url origin`, handling both
     `git@<host>:<owner>/<repo>.git` and
     `https://<host>/<owner>/<repo>` with an optional `.git` suffix, and
     **confirm the parsed value with the user** before recording it. Do
     **not** use a bare `gh repo view` for this: inside a fork it resolves
     to the *upstream*. Use the explicit target syntax each subcommand
     supports: `gh repo view <owner/repo>` takes a positional repository;
     applicable issue, PR, and label commands use `--repo <owner/repo>`;
     `gh api` uses `repos/<owner>/<repo>/...` in its endpoint.
   - **Label mapping.** This step is the **sole home of the stock-label
     defaults**. `dev-setup` is exempt from the repo-agnostic rule that
     binds the worker skills, so it may carry an opening proposal:
     `enhancement` for a feature request, `bug` for a bug report, and
     `documentation` as the additive docs-only label. That is a
     **proposal, not a value**: reconcile it against
     `gh label list --repo <owner/repo>` and confirm before recording. The
     repository's real taxonomy wins over the stock names every time — a
     repo that uses `kind/bug` records `kind/bug`.
   - **Changelog.** Detect a changelog from the same candidate list
     `dev-pr-open` uses: `CHANGELOG.md`, `CHANGES.md`, `docs/CHANGELOG.md`,
     a `.changeset/` directory, a `changelog.d/` directory. Propose what you
     find, confirm it, and record both the file and a one-line description
     of its entry format. `none` is a valid, final answer.
   - **Draft-PR policy.** Ask whether pull requests should open as drafts.
   - **When `gh` is missing or unauthenticated**, leave the affected rows as
     `{TBD: ...}` and surface them in your report rather than guessing.
     `dev-issue` handles an unresolved row by asking with a live label
     list, so a `{TBD}` here is recoverable, not fatal.

8. **Scaffold or audit `<TARGET>\AGENTS.md`.**

   **If it does not exist** — this is the common case for a fresh repo:
   - Ask the git question for this file if (and only if) the mode is
     `exclude`: *"`AGENTS.md` is normally a tracked file that helps
     everyone. In `exclude` mode, should it be tracked and committable, or
     kept local via `.git/info/exclude` like the skills?"* Offer **tracked
     (recommended)** and **local**. In `include` mode it is always tracked;
     do not ask.
   - Copy `TEMPLATE` to `<TARGET>\AGENTS.md` and fill every `{TBD: ...}`
     marker from step 7 — including every row inside the
     `## GitHub Integration` sentinel block, from step 3.5's answer and
     step 7's GitHub detection, and the settings and role assignments in
     `### Subagent model policy`, from step 3.6's answer. If
     `TEMPLATE` is missing, author the file directly with the sections
     listed under "Required AGENTS.md sections" below.
   - Leave a `{TBD: <what to find>}` marker only for something you genuinely
     could not determine, and list every remaining marker in your report. A
     marker is a visible request for input; a plausible-looking invented
     command is a silent trap. Prefer the marker.

   **If it already exists** — do **not** overwrite it. Audit instead:
   - Read it and check it against the required section list.
   - Report which required sections are missing or empty, and which recorded
     commands you could not corroborate from the repo's build metadata.
   - Audit readiness probes and pin policy, generated-path preservation,
     platform/permission limits, and validation-receipt freshness guidance.
     Propose targeted additions; never overwrite existing policy or
     auto-provision missing prerequisites.
   - **If the `## GitHub Integration` section is absent**, offer to append
     **only** the sentinel block, filled from step 3.5 and step 7, leaving
     the rest of the file untouched. Reproduce the opener and closer exactly
     as defined in `templates/AGENTS.template.md`, which is the normative
     source for both strings:

     ```markdown
     <!-- >>> dev-* github integration (managed by dev-* skills) >>> -->
     <!-- <<< dev-* github integration (managed by dev-* skills) <<< -->
     ```

     These are **not** the ignore-file sentinels above: different strings,
     a different comment syntax, and a different file. Never substitute one
     pair for the other.
   - **If the `### Subagent model policy` table is absent** — which it is
     in every `AGENTS.md` that predates this feature — offer to append it
     under `## Agent guardrails`, filled from step 3.6, and to retire any
     standing "subagents must use the same model configuration" bullet in
     favor of a pointer to the table. Say plainly that declining leaves
     the repo on `uniform`, because an absent table *is* `uniform`;
     nothing breaks, and nothing gets cheaper.
   - **If a model policy exists**, retain its resolved settings on a
     normal refresh. With explicit approval for a policy change, replace
     only that subsection and retire conflicting old model instructions;
     do not append another policy or leave stale role assignments active.
     Older two-row uniform/tiered configurations need no new role table.
   - **If the section exists and its `Repository` row disagrees with the
     target's own `origin` remote**, report it as a finding. A forked repo
     inherits the upstream's tracked `AGENTS.md`, so this is the expected
     symptom of a fork — and publishing to the upstream is the worst outcome
     the integration can produce.
   - Offer to append the missing sections (pre-filled from step 7) and to
     correct anything demonstrably stale. Make no edit to an existing
     `AGENTS.md` without the user's go-ahead.

9. **Verify.** Confirm and report pass/fail for each:
   - All ten `SKILL.md` files are present under
     `<TARGET>\.agents\skills\`.
   - Every file beneath each canonical worker directory is present at
     the same relative path in the target and has the same SHA-256 hash.
     In particular, verify the three HTML assets and design reference
     beneath `dev-explore`, and beneath `dev-plan\references\` the
     handoff, model-assignment, and harness contracts, the three
     `harness-*.md` adapters, and the eight `roles\dev-*.md` briefs.
     Report every support file's relative path and source/target hashes;
     a missing file, path mismatch, or hash mismatch fails verification.
     A skill-file count alone is insufficient. Apply this check on
     refreshes and in both git modes, including ignored support files.
   - **For each selected harness, its layer is complete and matches the
     canonical source by hash.** `claude-code`: ten stubs under
     `<TARGET>\.claude\skills\dev-*\SKILL.md` and eight wrappers under
     `<TARGET>\.claude\agents\`. `copilot`: eight wrappers under
     `<TARGET>\.github\agents\`. `codex`: nothing beyond
     `.agents\skills\`. No `dev-setup` stub was installed.
   - **Every Claude Code stub's front matter is byte-identical to its
     skill's.** A stub whose `description` has drifted triggers on the
     wrong requests, or not at all, while the real skill looks correct.
   - **Every wrapper names a brief that exists**: the
     `roles\<name>.md` path in its body resolves under
     `<TARGET>\.agents\skills\dev-plan\references\`, and its `name`
     matches its filename.
   - Every copied wrapper's tool list draws only on its harness's
     recognized vocabulary (step 4.6). Report **every** row, including
     the deliberate `(unrestricted)` ones — an omitted row reads
     exactly like a passing one, and this check exists precisely because
     the failure it catches is silent.
   - **Discovery, where you can observe it.** When this install is
     running under a selected harness and that harness lists newly
     added skills without a restart, confirm the ten skills appear in
     its skill list. Otherwise report discovery as unverified for that
     harness and name the check the user should make in a fresh session
     there. File integrity is not discovery: a perfect copy in a
     directory a harness does not read is an install that does nothing.
   - No legacy `.github\skills\dev-*\` directory remains, or the user
     declined its removal and the report says the duplicate remains.
   - Every copied skill's `description` is **≤ 1024 characters** (step 4.5).
     Report the measured length of each, not just a pass/fail — a skill
     sitting a few characters under the limit is one edit away from going
     invisible.
   - The sentinel block exists exactly once, in the file the mode requires,
     and not in the other one.
   - `exclude` mode: the ignore block **names all ten** skill directories,
     and `git -C <TARGET> check-ignore -q .agents/skills/dev-do` and
     `... scratch` both exit 0. The block also names every stub and
     wrapper installed for each selected harness, and `check-ignore -q`
     exits 0 for each of them — for example
     `.claude/skills/dev-do` and `.claude/agents/dev-stage-runner.md`.
     Check every installed path, including the HTML assets and the
     documentation reviewer, rather than treating these examples as
     proxies for the complete installation.
   - `include` mode: `git -C <TARGET> check-ignore -q scratch` exits 0, and
     `... .agents/skills/dev-do` exits non-zero (it must *not* be ignored).
     Every installed stub and wrapper must also exit non-zero.
   - `git -C <TARGET> status --porcelain` matches the mode: in `exclude`
     mode nothing new appears under `.agents/skills/dev-*/`,
     any selected harness's layer, or `scratch/`; in `include` mode the
     ten skill directories and each selected harness's stubs and
     wrappers appear as untracked and ready to stage.
   - The `## GitHub Integration` sentinel block appears **exactly once** in
     `<TARGET>\AGENTS.md`, with an `Enabled` row matching step 3.5's answer.
   - The `### Subagent model policy` table appears **exactly once**, with a
     `Policy` row matching step 3.6's answer and a `Mechanical-tier model`
     row that is an available confirmed model under `tiered` and `n/a`
     otherwise. Under `role-based`, the confirmed role table appears
     once with a resolved default and no unknown roles or ambiguous
     selections; every multiple-model row is either a `one of:` pool of
     at least two distinct concrete models or the bare `review` list.
     When selections are provider-qualified, the `Providers` table
     appears once, names every provider a selection uses, and records a
     confirmed mechanism or `none` for each. Outside that
     policy, new configurations record role assignments `n/a`; legacy
     uniform/tiered tables without them remain valid. Under `auto`
     (including role-level auto), identify the harness's supported
     automatic-selection mechanism. No model selection may remain
     `{TBD}` or silently fall back. Report which recorded selections
     are reachable from the harness running this install, and which
     depend on a recorded cross-provider mechanism.
   - `git -C <TARGET> diff --cached --quiet` exits 0 — you staged nothing.
   - `<TARGET>\AGENTS.md` exists, and its remaining `{TBD` markers are
     listed.

10. **Report back.** State: the resolved `TARGET`; the git mode and which
    file received the rules (plus any mode migration); the ten skills
    copied; the harnesses selected, the stubs and wrappers installed for
    each, each wrapper's tool-list result from step 4.6, and whether
    discovery was observed or is unverified per harness; any legacy
    layout found and what was done with it; the GitHub
    integration answer and every value recorded for it;
    the subagent model policy and its confirmed selections or automatic
    mechanism, including any caller-relaunch requirement and any
    selection unreachable from the current harness;
    the `AGENTS.md` outcome (created / audited) with every
    outstanding `{TBD}`; a compact summary of the detected stack; and the
    **next step** — *check that the skills appear in each selected
    harness's skill list in the target repo, starting a fresh session
    where they do not*. Confirm
    that **nothing was staged, committed, or pushed**, and that in `exclude`
    mode the shared `.gitignore` was left untouched.

## Required AGENTS.md sections

A target repo's `AGENTS.md` is complete when it has all of these. Use this
list both to fill the template and to audit an existing file.

| Section | Must answer |
|-|-|
| Preamble + precedence | Which file wins when this one and the repo disagree. |
| What this repository is | The framing fact that settles design arguments. |
| Repository layout | Where things live; which paths are ignored. |
| Toolchain pins | Versions, where pinned, exact-vs-floor, read-only resolution probes, generated-path preservation, platform/permission prerequisites. |
| Build | The exact command(s), per track, with the expected baseline. |
| Test | Runner, **valid filter syntax**, full / scoped / focused commands, receipt inputs/freshness, and required final/platform gates. |
| Lint / format | The command, or an explicit "there isn't one". |
| Run | How to start the app locally, with required configuration. |
| Code style | The authoritative config, and the rules an agent must not get wrong. |
| Architectural invariants | Decisions whose violation is a review Blocker. |
| Commit conventions | Types, subject style, and required trailers verbatim. |
| Scratch / slot convention | The `scratch/<MMDD>-<##>/` layout and that it is ignored. |
| GitHub Integration *(conditional)* | Whether the integration is on; and when on, the target repository, the resolved label mapping, the changelog location and format, and whether PRs open as drafts. |
| Agent guardrails | "Never invent a command", the **subagent model policy** table, plus repo-specific rules. |

Two rules for the content itself:

- **Say "not documented" rather than guessing.** An `AGENTS.md` that admits
  a gap is useful; one that contains a command nobody can run poisons every
  plan, review, and bug report built on it.
- **Record the anti-conventions too.** "`var` is idiomatic here, do not
  raise findings about it" prevents as much wasted review as a positive rule
  does.

And one rule for the conditional section: **the audit must not report
`## GitHub Integration` as missing or empty when its `Enabled` row says
`no`.** A declined repository is a *resolved* repository, and nagging it on
every re-run is exactly the behavior the off-by-default design exists to
avoid. The only thing the audit reports about a declined section is a
`Repository` row that disagrees with the target's `origin` remote — and
when `Enabled` is `no` there is no such row to disagree.

## Important Rules

- **Never commit or push.** Not in either mode, not for `AGENTS.md`, not for
  the skills. Leave staging to the user, and verify at the end that the
  index is clean.
- **`exclude` mode never touches `.gitignore`.** Personal rules belong in
  `.git/info/exclude`, resolved via `git rev-parse --git-path info/exclude`.
- **`include` mode never touches `.git/info/exclude`,** except to remove a
  stale sentinel block left by a previous `exclude`-mode run.
- **Name the skills explicitly in exclude rules.** No `dev-*` wildcard — it
  would hide skills this installer never created. The same goes for agent
  wrappers: name each `dev-*.md` file, never the `.claude/agents/` or
  `.github/agents/` directory, which the target may already be using
  for its own agents.
- **One body, thin harness layer.** Install the skills once under
  `.agents/skills/`. A harness gets stubs and wrappers that point at
  that copy, never a second copy of a skill or a role brief.
- **Copy the harness layer; never write it.** Stubs and wrappers come
  from the canonical source, where each harness reviews its own.
- **Never pin a `model:` into a role wrapper you copy.** Resolve the
  selected policy at dispatch, not in portable front matter. Neither a
  named role nor a built-in agent default may override that selection or
  weaken tool restrictions.
- **Idempotent.** Re-running must not duplicate rules and must cleanly
  refresh the copied skills. The sentinel block is what makes that possible;
  always write it.
- **Never copy `dev-setup` into the target.** Only the ten worker skills
  and each selected harness's `dev-*` stubs and wrappers are installed,
  and never the `dev-setup` stub.
  `dev-setup` lives solely in the canonical source.
- **A description over 1024 characters can make a skill invisible.** At
  least one supported harness drops such a skill silently at session start —
  no error, no entry in the agent's skill list, and an install that looks
  clean — so the limit is held for all of them. Measure every copied
  description, treat an over-limit skill as a blocking finding, and send the
  fix to the canonical source rather than patching the target's copy.
- **`AGENTS.md` is the deliverable.** The copy step is mechanical; the
  `AGENTS.md` step is the one that determines whether the loop works. Spend
  your effort there.
- **Never overwrite an existing `AGENTS.md`.** Audit, report, and offer.
- **Detect, then fill.** Base every value on real metadata in the target. Do
  not paste another repo's values. Leave an explicit `{TBD}` for anything
  you cannot determine and surface it in the report.
- **Don't destroy user data.** Only create `.agents/skills/dev-*/`, the
  selected harnesses' `dev-*` stubs and wrappers, the sentinel ignore
  block, `scratch/`, and (with permission) `AGENTS.md`. Do
  not modify unrelated files. If a non-skill file would be overwritten, stop
  and ask.
- **Do not assume the running session sees the install.** Some
  harnesses pick up new skills within a session and some only at
  session start. Tell the user to confirm the skills are listed in each
  selected harness, and to start a fresh session there if they are not.
- **Canonical source is the editable master.** To change skill behavior for
  all repos, edit the canonical source repo and re-run `dev-setup` per repo.
  Editing a target repo's copied skill only affects that repo — and a re-run
  will overwrite it.
