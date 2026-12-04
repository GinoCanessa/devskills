# AGENTS.md

Canonical, machine-readable conventions for automated agents working in
**devskills**. This file is the single source of truth that the
`.agents/skills/dev-*` skills read before naming any build, test, or lint
command.

**Precedence.** This file is authoritative for commands, conventions, and
invariants an agent must follow. [`README.md`](README.md) is authoritative
for what the skills do and how to install them. If this file contradicts the
repository itself, the repository wins — fix this file.

---

## What this repository is

The **canonical source** for the `dev-*` agent skills, which run under
Claude Code, Codex, and Copilot CLI. It contains no
application code: it is a documentation repository whose artifacts are
markdown skill definitions and portable documentation assets copied into
*other* repositories by `dev-setup`.

The framing fact that settles arguments here: **the ten worker skills
must contain zero repository-specific knowledge.** Anything that varies
between repositories belongs in that repository's own `AGENTS.md`, not in a
skill. If a proposed edit to `dev-do`, `dev-plan`, `dev-approach`,
`dev-review`, `dev-request`, `dev-report`, `dev-issue`, `dev-pr-open`, or
`dev-complete`, or `dev-explore` mentions a concrete build command, a
project name, a language, or a framework as anything other than a neutral
example or a portable output format, it is wrong.

`dev-explore`'s HTML, stylesheet, and theme-selection assets define its
portable output format, not a target repository's application stack.
They must contain no target-specific content or external dependencies.

`dev-setup` is the one exception: it is the installer, so it legitimately
knows about stacks, detection heuristics, and git plumbing.

**One body, thin harness layer.** A harness is not a repository: the
same target is worked from several, and a slot planned under one is
executed or reviewed under another. So every skill and role brief
exists once, names no harness-specific agent or tool, and reaches the
harness through `dev-plan\references\harness.md` and one adapter per
harness. The only per-harness files are the adapters, the discovery
stubs, and the role wrappers — and none of those carries instructions
of its own.

---

## Repository layout

| Path | Contents |
|-|-|
| `.agents/skills/dev-setup/` | The installer skill. Knows about stacks and git plumbing. Never copied into a target. |
| `.agents/skills/dev-request/` | PM role — authors `featurerequest.md`. |
| `.agents/skills/dev-report/` | Tech Lead role — authors `bugreport.md`. |
| `.agents/skills/dev-approach/` | Eng Lead ×3 + Judge — authors `approach-a\|b\|c.md` and `approach.md`. |
| `.agents/skills/dev-plan/` | Eng Lead role — authors `plan.md`. |
| `.agents/skills/dev-do/` | Engineer role — executes `plan.md`, commits locally. |
| `.agents/skills/dev-review/` | Eng Lead + QA Lead roles — authors `review.md`. |
| `.agents/skills/dev-issue/` | GitHub issue writer — sole writer of issues and of the `Issue` binding row; owns the Resolve-and-Record Protocol. |
| `.agents/skills/dev-pr-open/` | Push + PR — the only skill permitted to do either. |
| `.agents/skills/dev-complete/` | Orchestrator role — drives the whole chain in one invocation; owns no artifact. |
| `.agents/skills/dev-explore/` | Documentation-only loop — owns exploration artifacts and Markdown or static HTML output, including the portable theme assets. |
| `.agents/skills/dev-plan/references/roles/` | The eight role briefs (`dev-approach-author`, `dev-approach-judge`, `dev-change-reviewer`, `dev-eng-reviewer`, `dev-explore-reviewer`, `dev-implementer`, `dev-qa-reviewer`, `dev-stage-runner`). Plain markdown, no front matter; copied with `dev-plan`. |
| `.agents/skills/dev-plan/references/harness*.md` | The harness contract and one adapter per harness: built-in slot names, dispatch, fresh context, access enforcement, model controls. |
| `.claude/skills/dev-*/SKILL.md` | Claude Code discovery stubs: the skill's front matter plus a pointer to `.agents/skills/`. Claude Code does not read `.agents/skills/`. |
| `.claude/agents/dev-*.md` | Claude Code role wrappers: `tools` allowlist plus a pointer to the brief. |
| `.github/agents/dev-*.md` | Copilot CLI role wrappers: `tools` list, `user-invocable: false`, plus a pointer to the brief. |
| `templates/AGENTS.template.md` | The `AGENTS.md` skeleton `dev-setup` fills in for a target repo. |
| `scratch/` | Local feature requests / plans / analyses (**ignored**). |

The skills live under `.agents/skills/`, which Codex and Copilot CLI
discover directly; the `.claude/` stubs make the same copy discoverable
to Claude Code. A session opened in this repo under any of the three can
therefore run `dev-setup` directly. This repository's layout **is** the
layout `dev-setup` installs, minus `dev-setup` itself.

**Role briefs and wrappers are repo-agnostic too.** They ship to every
target alongside the skills, so the same prohibition applies: no project
name, no language, no framework, and — because which model a role runs
is a repo-specific choice — **no `model:` property**. A brief carries
the role; a wrapper carries only `name`, `description`, the tool
restriction in its harness's vocabulary, and the pointer. Copilot
wrappers also set `user-invocable: false`: they are dispatched by
skills, not chosen from a picker.

**Each harness reviews its own layer.** A change to an adapter, a stub,
or a wrapper is checked in a live session of that harness, against its
real tool list. A Codex session's claim about Claude Code's tools, or
the reverse, is a hypothesis to be confirmed there.

---

## Toolchain pins

None. This repository has no compiler, no package manager, and no lockfile.
Its only tools are `git` and a text editor.

---

## Build

There is no build. Do not invent one, and do not add one.

---

## Test

There is no automated test suite. Do not invent one, and do not add a test
framework.

Verification here is by **inspection**, and it is mandatory before calling a
change to a skill done:

1. **Front matter parses.** Every `SKILL.md` starts with a `---` fenced YAML
   block containing exactly `name` and `description`, and `name` matches the
   containing directory.

   ```powershell
   Get-ChildItem .agents\skills -Directory | ForEach-Object {
     $f = Join-Path $_.FullName 'SKILL.md'
     $name = (Select-String -Path $f -Pattern '^name:\s*(\S+)').Matches[0].Groups[1].Value
     '{0,-14} {1}' -f $_.Name, $(if ($name -eq $_.Name) { 'ok' } else { "MISMATCH: $name" })
   }
   ```

2. **No repo-specific leakage** in the **portable** files — the worker
   skills (with their role briefs and adapters) *and* the harness layer
   of stubs and wrappers, all of which ship to every target.
   The glob form covers skills and agents added later automatically;
   `dev-setup` is excluded because this file exempts the installer. This
   must return nothing:

   ```powershell
   $portable = @(Get-ChildItem .agents\skills, .claude\skills -Directory `
                   -Exclude dev-setup | Get-ChildItem -Recurse -File) +
               @(Get-ChildItem .claude\agents, .github\agents -File `
                   -Filter 'dev-*.md')
   $portable | Select-String -Pattern 'FhirTx|MeetingAssistant|dotnet-fhir-tx|meeting-assistant'
   ```

   **`$portable` is the unit these prohibitions apply to**, not
   `.agents\skills`. Checks 5, 6, and 9 reuse it verbatim for the same
   reason: a role brief or wrapper is copied into a target byte-for-byte, so
   a project name baked into one leaks exactly as far as a project name
   baked into a skill. Keeping the four checks on one definition means a
   later artifact class is covered by editing it in one place.

3. **Cross-skill references resolve.** Skill names cited in one skill exist
   as directories; file names cited (`featurerequest.md`, `bugreport.md`,
   `approach-a.md`, `approach-b.md`, `approach-c.md`, `approach.md`,
   `plan.md`, `review.md`, `AGENTS.md`) match what the authoring skill
   actually writes.
   The separate exploration loop owns `request.md`, `approaches.md`,
   `outline.md`, `sources.md`, and `review.md`.

4. **Real-world check.** For a non-trivial change, run `dev-setup` against a
   throwaway `git init` repo in both `include` and `exclude` mode and
   confirm the verification list in step 9 of that skill passes.

5. **No baked-in target repository.** No worker skill hardcodes a GitHub
   repository; every `--repo` argument is an `<angle-bracket>` placeholder.
   This must return nothing:

   ```powershell
   $portable = @(Get-ChildItem .agents\skills, .claude\skills -Directory `
                   -Exclude dev-setup | Get-ChildItem -Recurse -File) +
               @(Get-ChildItem .claude\agents, .github\agents -File `
                   -Filter 'dev-*.md')
   $portable | Select-String -Pattern '--repo\s+(?!<)'
   ```

   Paired **inspection**, deliberately not a command: every `gh` invocation
   that *writes* — `issue create`, `issue edit`, `issue comment`,
   `pr create`, `api … --method` — passes `--repo`, or carries
   `<owner>/<repo>` in the `gh api` path, sourced from the `Repository` row
   of the target's `## GitHub Integration` section. This half is not a
   regex because any mechanical pattern for it also matches the skills' own
   prohibition prose — a line reading "never a bare `gh issue create`" —
   and would therefore fail permanently.

6. **No label names in worker skills.** The stock-label defaults live only
   in `dev-setup`. This must return nothing:

   ```powershell
   $portable = @(Get-ChildItem .agents\skills, .claude\skills -Directory `
                   -Exclude dev-setup | Get-ChildItem -Recurse -File) +
               @(Get-ChildItem .claude\agents, .github\agents -File `
                   -Filter 'dev-*.md')
   $portable | Select-String -Pattern '`(enhancement|bug|documentation)`'
   ```

   Two design points a reader will otherwise undo. The **backtick
   anchoring** is load-bearing: a bare `documentation` matches `dev-do`'s
   existing "source, tests, documentation, configuration" line and would
   fail forever, while the backtick-quoted label form returns clean.
   Artifact vocabulary — `bugreport.md`, "bug report" — is unaffected
   because it is never backtick-quoted as a bare word. And **`dev-setup` is
   excluded** because this file already exempts the installer; it is the
   sole home of the stock-label proposal, which it reconciles against
   `gh label list` before recording.

7. **Every `description` is ≤ 1024 characters.** A skill whose front-matter
   `description` exceeds 1024 characters is dropped silently at session
   start by at least one supported harness — it never loads, never appears
   in the agent's skill list, and raises no error. The limit is held for
   every harness, because one copy serves them all. Because this repo is the
   canonical source, an over-limit description here propagates to every repo
   that runs `dev-setup`. This must report `ok` for all eleven skills:

   ```powershell
   Get-ChildItem .agents\skills -Directory | ForEach-Object {
     $raw = Get-Content (Join-Path $_.FullName 'SKILL.md') -Raw
     $d = [regex]::Match($raw, '(?m)^description:(.+)$').
            Groups[1].Value.Trim().Trim('"')
     '{0,-12} {1,5} {2}' -f $_.Name, $d.Length,
       $(if ($d.Length -le 1024) { 'ok' } else { 'TOO LONG' })
   }
   ```

   Count the description **value** only — not the `description:` key and
   not the surrounding quotes. The `.Trim().Trim('"')` order is
   load-bearing: these files are CRLF, so the captured group ends with a
   carriage return, and trimming the quote first leaves both the `\r` and
   the closing `"` in the count. Treat anything above roughly 1000 as
   needing a trim before you add to it: the failure is silent, so there is
   no feedback loop that would catch it later. `dev-setup` runs the same
   check against the skills it installs.

8. **Cross-skill section citations resolve.** A `` `dev-x` § *Section* ``
   citation must name a real, navigable heading in the cited skill, and a
   bare `§ *Section*` pointer must name one in its own file. Nothing
   guarded this before `dev-complete`, which made cross-skill coupling
   the densest surface in the repository. This must return nothing, from
   both arms:

   ```powershell
   $H = @{}
   Get-ChildItem .agents\skills -Directory | ForEach-Object {
     $raw  = Get-Content (Join-Path $_.FullName 'SKILL.md') -Raw -Encoding utf8
     $body = [regex]::Replace($raw, '(?ms)^```.*?^```', '')
     $H[$_.Name] = @([regex]::Matches($body, '(?m)^#{2,4}\s+(.+?)\s*$') |
                     ForEach-Object { $_.Groups[1].Value })
   }
   Get-ChildItem .agents\skills -Recurse -File -Filter SKILL.md | ForEach-Object {
     $n    = $_.Directory.Name
     $flat = (Get-Content $_.FullName -Raw -Encoding utf8) -replace '\s+', ' '
     # arm 1 — cross-skill citations
     [regex]::Matches($flat, '`(dev-[a-z-]+)`[^`§]{0,40}§\s+\*([^*]+)\*') |
       ForEach-Object {
         $t = $_.Groups[1].Value; $s = $_.Groups[2].Value.Trim()
         if (-not $H.ContainsKey($t))    { "$n -> $t : NO SUCH SKILL" }
         elseif ($H[$t] -notcontains $s) { "$n -> $t § *$s* : NO SUCH SECTION" }
       }
     # arm 2 — intra-file pointers, after removing every file-qualified one
     $bare = [regex]::Replace($flat, '`[^`]+`[^`§]{0,40}§\s+\*([^*]+)\*', '')
     [regex]::Matches($bare, '§\s+\*([^*]+)\*') | ForEach-Object {
       $s = $_.Groups[1].Value.Trim()
       if ($H[$n] -notcontains $s) { "$n : § *$s* : NO SUCH SECTION (own file)" }
     }
   }
   ```

   Four design points a later reader will otherwise undo. **Fenced code
   blocks are stripped before headings are collected**: a `SKILL.md`
   embeds its artifact's template, and those `##` lines are *artifact*
   sections, not sections of the skill. Counting them lets a citation
   resolve against a heading no reader of that skill can navigate to —
   and stripping them is what exposed one of the three breaks this check
   was written to catch, `dev-complete` → `dev-review` § *Next Steps*,
   whose target exists only inside `dev-review`'s report template. **The
   match is exact**, with no prefix or substring fallback: a fuzzy check
   is one that quietly stops catching things, and the substring form
   would have passed two of the three real breaks. **Citations are
   matched on whitespace-normalized whole-file text, never line by
   line**, because prose wraps at 76 columns and a citation routinely
   straddles a line break — one of the three breaks found here,
   `dev-plan` → `dev-pr-open` § *Body assembly*, wraps mid-citation and
   is invisible to any line-oriented scan. (A line-oriented variant does
   catch the other two; the claim is that it misses this one, not that it
   reports a clean run.) And **the skill-name gap is deliberate**:
   `` [^`§]{0,40} `` rather than `\s+`, so that the
   "…`dev-issue` **under its** § *The Issue Binding*" form is checked.
   That form is live in three files, and a strict-adjacency regex
   silently skips all of them; the relaxed form collects 12 citations
   against the strict form's 9 and reports the same breaks and no others.

   Two limits, so nobody reads more assurance into the check than it
   gives. **A heading containing a literal `*` cannot be cited** —
   `\*([^*]+)\*` captures only up to the inner asterisk and would report
   a false break; `dev-complete` has one such heading today, and it is
   uncited. And **arm 2 is best-effort**: stripping every file-qualified
   citation first means a genuine intra-file pointer sitting within 40
   characters of an unrelated backticked filename is skipped. Both are
   false *negatives*, never false positives, which is the right direction
   for a check that must never fail spuriously.

   Paired **inspection**, in the style check 5's note uses: `dev-do`'s
   yield conditions are cited **by name** — blocked-phase,
   scope-exceeded, pre-flight, self-modification — in `dev-complete`
   § *The Standing Directive*. Renumbering or renaming them is a breaking
   change, so re-read that section in the same commit. No regex guards
   it, because the citation is prose.

   Every cross-skill citation points at a **worker** skill, so the check
   passes unchanged inside a target repository, where `dev-setup` is
   never installed. Preserving that property is why `dev-complete`'s one
   `dev-setup` citation was dropped rather than left as provenance.

9. **No model id in a worker skill.** Which model a tier resolves to is
   repo-specific and belongs in the target's `AGENTS.md`; a worker skill
   names only the task role and tier. The pattern matches vendor-prefixed id
   forms, whichever harness's catalog spells them. This must return nothing:

   ```powershell
   $portable = @(Get-ChildItem .agents\skills, .claude\skills -Directory `
                   -Exclude dev-setup | Get-ChildItem -Recurse -File) +
               @(Get-ChildItem .claude\agents, .github\agents -File `
                   -Filter 'dev-*.md')
   $portable | Select-String -Pattern '(claude|gpt|gemini|grok|mai)-[a-z0-9.-]*[0-9]'
   ```

   **The tier word between the family and the version is why the class
   is `[a-z0-9.-]*` rather than an immediate digit.** Anchoring the digit
   directly to the family name — `(claude|gpt|…)-[0-9]` — only matches
   the older `claude-3-5-sonnet` shape and misses every current id:
   `claude-haiku-4.5`, `claude-sonnet-4-5`, and `claude-opus-5` all pass
   it silently, and those are the shape of every id this repository
   records in its own role table. A check that cannot catch the values
   in the table below it is not a check.

   `dev-setup` is excluded on the usual grounds, and it is the one skill
   that legitimately *proposes* a mechanical-tier model — it has to, since
   it is what fills the row in. The proposal is reconciled with the user
   before it is recorded, exactly as the stock-label proposal in check 6
   is reconciled against `gh label list`.

   Paired **inspection**, deliberately not a command: a fanning-out worker
   skill carries a `## Sub-Agent Model Tier` section that classifies
   **its own** roles, and every sub-agent that skill names elsewhere
   appears in that classification. A role named in the workflow but
   missing from the table resolves to no tier at all, and the "when in
   doubt, reasoning" fallback then silently makes the policy a no-op for
   it. No regex catches an *omission*.

10. **Role wrappers parse, point at a real brief, and carry no model
    pin.** Every brief in `roles\` has a wrapper in **each** wrapper
    directory. Every wrapper starts with a `---` fenced YAML block whose
    `name` matches the filename, carries the required `description`,
    and names its own brief in its body; a Copilot wrapper also sets
    `user-invocable: false`. None sets `model:`, for check 9's reason.
    A brief itself carries no front matter. This must report `ok` on
    every row and print nothing else:

    ```powershell
    $roles  = '.agents\skills\dev-plan\references\roles'
    $briefs = (Get-ChildItem $roles -Filter 'dev-*.md' -File).BaseName
    Get-ChildItem $roles -Filter 'dev-*.md' -File | ForEach-Object {
      if ((Get-Content $_.FullName -TotalCount 1) -eq '---') {
        "  $($_.BaseName): BRIEF HAS FRONT MATTER"
      }
    }
    foreach ($dir in '.claude\agents', '.github\agents') {
      $names = (Get-ChildItem $dir -Filter 'dev-*.md' -File).BaseName
      Compare-Object $briefs $names | ForEach-Object {
        "  ${dir}: {0} {1}" -f $_.SideIndicator, $_.InputObject
      }
      Get-ChildItem $dir -Filter 'dev-*.md' -File | ForEach-Object {
        $raw = Get-Content $_.FullName -Raw -Encoding utf8
        $fm  = [regex]::Match($raw, '(?s)\A---\r?\n(.*?)\r?\n---').Groups[1].Value
        $nm  = [regex]::Match($fm, '(?m)^name:\s*(\S+)').Groups[1].Value
        $ok  = ($nm -eq $_.BaseName) -and
               ($fm -match '(?m)^description:\s*\S') -and
               ($raw -match "roles/$($_.BaseName)\.md") -and
               ($dir -ne '.github\agents' -or
                $fm -match '(?m)^user-invocable:\s*false')
        '{0,-15} {1,-22} {2}' -f $dir, $_.BaseName,
          $(if ($ok) { 'ok' } else { 'BAD WRAPPER' })
        if ($fm -match '(?m)^model:') { "  $($_.BaseName): MODEL PINNED" }
      }
    }
    ```

    Every property here fails **silently**, which is why they are checked
    mechanically: a missing `description` is what a harness rejects, a
    `name` that does not match the filename is what makes a skill's
    `dev-eng-reviewer` dispatch resolve to nothing, a wrapper pointing at
    a brief that was renamed loads a role with no instructions, and a
    missing `user-invocable: false` is what puts internal roles in the
    user's `/agent` picker. Whether each wrapper's tool list is
    **right** for its role is an inspection against the access table in
    `harness.md`, and belongs to that harness's own review.

11. **Every role a skill names exists, and `dev-setup`'s copies of the list
    are current.** Two arms, because the risk has two shapes: a skill that
    dispatches an agent that never shipped falls through to its
    general-purpose fallback — quietly, and at full price — and a
    `dev-setup` whose hardcoded exclude-block list has drifted leaves a
    newly added agent tracked in a repo that asked for `exclude`. This must
    return nothing from both arms:

    ```powershell
    $have   = (Get-ChildItem .agents\skills\dev-plan\references\roles `
                 -Filter 'dev-*.md' -File).BaseName
    $skills = (Get-ChildItem .agents\skills -Directory).Name
    # arm 1 — agents cited in a worker skill
    Get-ChildItem .agents\skills -Directory -Exclude dev-setup |
      Get-ChildItem -Recurse -File | ForEach-Object {
        $f = $_
        [regex]::Matches((Get-Content $f.FullName -Raw -Encoding utf8),
                         '`(dev-[a-z-]+)`') |
          ForEach-Object {
            $n = $_.Groups[1].Value
            if ($skills -notcontains $n -and $have -notcontains $n) {
              "$($f.Directory.Name) -> $n : NO SUCH AGENT"
            }
          }
      }
    # arm 2 — the filename list dev-setup writes into an exclude block
    $setup = Get-Content .agents\skills\dev-setup\SKILL.md -Raw -Encoding utf8
    foreach ($root in 'claude', 'github') {
      $listed = [regex]::Matches($setup, "/\.$root/agents/(dev-[a-z-]+)\.md") |
                  ForEach-Object { $_.Groups[1].Value } | Sort-Object -Unique
      Compare-Object ($have | Sort-Object) $listed | ForEach-Object {
        "dev-setup .$root list: {0} {1}" -f $_.SideIndicator, $_.InputObject
      }
    }
    ```

    **Arm 1 resolves every backticked `dev-*` token against both
    directories and reports what neither explains.** It deliberately does
    *not* match on role-name shape — a suffix list of `author`, `judge`,
    `reviewer`, `runner` reads as though it generalizes, but it only ever
    catches roles someone remembered to name that way, and it silently
    stopped covering the set the day `dev-implementer` was added.
    Subtracting the two directories needs no list at all: a token is a
    skill, an agent, or a defect, and adding either kind of file extends
    the check by existing. `dev-setup` stays in `$skills` so a citation of
    the installer resolves, and check 3 still owns whether a skill
    reference points at a real skill; this arm only asks whether *some*
    directory explains the name.

    **Arm 1 deliberately excludes `dev-setup`, and arm 2 is why.** The
    installer never *dispatches* an agent; it names them as bare paths
    inside a fenced ignore block, a form arm 1's backtick anchor cannot
    match and should not — an ignore rule is not a dispatch. Running arm 1
    over `dev-setup` would therefore report nothing however stale that
    list got, which is precisely the file where staleness costs something.
    Arm 2 compares each harness's list against the briefs in both
    directions, so it catches a role added without an ignore rule *and*
    a rule left behind after a role was removed.

12. **The documentation starter works without a toolchain.** Inspect
    `dev-explore`'s HTML contract and its three assets. Check local
    references, labelled theme controls, no remote dependencies, and
    absence of target-specific content. Open a filled-in copy in an
    available browser and check all five palettes in light and dark,
    system preference changes, explicit overrides, storage failure,
    reload and cross-page persistence, no-script reading, narrow screens,
    keyboard focus, and print output. Check contrast against the
    contract's numerical thresholds. Record unavailable browser checks
    honestly; do not install a framework.

    Reuse the browser's native inspection or automation support and
    existing local tools for these checks; temporary inspection scripts
    belong in the session workspace, not in a new repository test suite.
    Installer verification must compare every copied support file's
    relative path and hash, not just count `SKILL.md` files.

13. **Walk the proportional loop's decision paths.** Inspect the changed
    contracts, without activating the separate sealed-handoff protocol:
    readiness failure before edits yields one bounded unblock request
    and no unchanged-input retry or code-attempt charge; all authors and
    the judge use one settled six-field product-contract revision.
    Explicit alternatives/review depth override lightweight routing.
    Exercise unchanged ready-plan reuse, a one-criterion revision,
    changed baseline/dependencies/platform, and an interrupted active
    owner. Confirm targeted revalidation preserves execution history,
    and a delayed reply never starts a duplicate author. Check that
    invalidated receipts rerun affected checks while final and commit
    gates remain mandatory; missing usage clocks stay unavailable.
    Check standalone execution refuses a changed or unknown contract
    before writes. A final-only criterion change after completion must
    rerun the final gate without phase replay or commits. Retain a
    retired selection while planning directly only with current owner
    evidence. Inspect report rendering with an absolute checkout path
    and private service origin: require relative paths, safe references,
    and marked evidence redactions instead.
    These are inspection cases, not a new test framework or proof of
    future task savings. README's matched-task pilot measures those.

14. **Walk model-assignment decisions.** Inspect uniform/tiered legacy
    settings, absent-policy fallback, `role` normalization, specific-role
    versus domain versus default precedence, and default `inherit` / `auto`.
    Resolve both single-model role assignments and multiple independent
    review models. Confirm each selected model covers every required track,
    budgets count all invocations/rechecks, and one coordinator owns the
    report. Walk a `one of:` pool: user override, continuation (fix round,
    resume) keeping its member, balance with both members reachable, one
    reachable member, none reachable, a caller that is itself a member, and
    a recorded reassignment. Reject a bare list outside `review` and a
    one-member pool. Confirm a pool adds no concurrency or budget and never
    runs one task twice, and that provider-qualified IDs resolve through the
    `Providers` table rather than an improvised bridge. Inspect
    stage-wrapper and fallback-agent classification, unsupported
    models/options, malformed role tables, running-caller mismatch, and true
    harness auto versus inherited omission. Refresh must preserve recorded
    choices; policy changes retire stale assignments only with approval.
    Verify the shared model-assignment reference is copied and hash-checked
    in both git modes. These are inspection cases, not a new test framework.

15. **The harness layer mirrors the one body.** Every skill has a Claude
    Code stub whose front matter is byte-identical to the skill's own,
    no stub exists without a skill, and the three adapters the contract
    names exist. This must report `ok` on every row and print nothing
    else:

    ```powershell
    $re = '(?s)\A---\r?\n.*?\r?\n---\r?\n'
    $skills = (Get-ChildItem .agents\skills -Directory).Name
    $stubs  = (Get-ChildItem .claude\skills -Directory -Filter 'dev-*').Name
    Compare-Object $skills $stubs | ForEach-Object {
      "  stub set: {0} {1}" -f $_.SideIndicator, $_.InputObject
    }
    foreach ($n in $skills) {
      $a = [regex]::Match((Get-Content ".agents\skills\$n\SKILL.md" -Raw), $re).Value
      $b = [regex]::Match((Get-Content ".claude\skills\$n\SKILL.md" -Raw), $re).Value
      '{0,-14} {1}' -f $n, $(if ($a -and $a -ceq $b) { 'ok' } else { 'STUB DRIFT' })
    }
    foreach ($h in 'claude-code', 'codex', 'copilot') {
      $f = ".agents\skills\dev-plan\references\harness-$h.md"
      if (-not (Test-Path $f)) { "  MISSING ADAPTER: $f" }
    }
    ```

    **A stub's `description` is what its harness triggers on**, so a
    stub left behind when a skill's description is edited makes the
    skill fire on the old wording under one harness and the new under
    another. Edit the skill, then regenerate the stub's front matter in
    the same change. Check 7's limit therefore covers the stubs too.

    Paired **inspection**, deliberately not a command, and owned per
    harness: in a live session of each harness, confirm the skills
    appear in its skill list, that a named role dispatches as its
    adapter says, that a read-only role's access is enforced or the
    adapter says it is prose-only, and that the adapter's built-in slot
    table names agents that session can actually dispatch. Record the
    harness version in the adapter. A harness nobody could open is
    recorded as unverified, not assumed.

---

## Lint / format

No separate lint step. Do not add one.

---

## Run

There is no application. The skills are loaded by the harness from
`.agents/skills/`, or through the `.claude/skills/` stubs. The
documentation starter can be opened directly in a browser; it requires
no build.

To exercise a change, confirm the harness has picked it up. Some
harnesses reload a changed skill within the session and some only at
session start; a role dispatched as a fresh sub-agent re-reads its
brief from disk either way. When in doubt, start a fresh session.

---

## Code style

Markdown is authored for a model to read. The static documentation
starter uses plain HTML, CSS, and a dependency-free theme script; it must
not acquire a build system or application logic.

- UTF-8, CRLF, final newline, no trailing whitespace.
- **Wrap prose at 76 columns.** Every existing skill does; keep diffs
  reviewable.
- 2-space indent for nested list items; fenced code blocks always carry a
  language tag.
- `##` for top-level sections within a skill. `#` is used once, for the
  title.
- **Second person, imperative.** "You resolve the path", "Never invent a
  command". The reader is the agent executing the skill.
- **Bold the rule, then explain it.** The `- **Rule.** Explanation.` shape
  in every "Important Rules" section is load-bearing — it survives skimming.
- Placeholders are `{TBD: what to find}` in templates and `<angle-brackets>`
  in command examples.
- Match the surrounding file. Consistency with neighbouring skills beats any
  general preference.

### Architectural invariants

These are decisions, not preferences. Violating one is a review Blocker.

- **Worker skills are repo-agnostic.** See "What this repository is". The
  ten worker skills must be safe to copy byte-for-byte into any
  repository.
- **`AGENTS.md` is the only repo-specific channel.** A worker skill that
  needs repository knowledge must instruct the agent to *read `AGENTS.md`*,
  with a documented fallback to `README.md` / `CONTRIBUTING.md` and an
  obligation to state which source was used. Never re-introduce an embedded
  `## Repository Profile` block.
- **Never invent a command.** Every skill that names a build, test, or lint
  command must require it to come from `AGENTS.md`, and must say "stop and
  ask" rather than substitute a guess.
- **The loop's file ownership is fixed.** `featurerequest.md` →
  `dev-request`, `bugreport.md` → `dev-report`, `approach-a.md` /
  `approach-b.md` / `approach-c.md` / `approach.md` → `dev-approach`,
  `plan.md` → `dev-plan` (created) and `dev-do` (updated), `review.md` →
  `dev-review`. No skill writes another's file, and `dev-complete` writes
  **none** of them — it orchestrates, and every slot file is still written
  by the skill that owns it. `dev-plan` and `dev-do` treat the source
  request as read-only, and `dev-plan` treats the four approach artifacts
  as read-only in exactly the same way. The `Issue`
  binding row is the one value in **every implementation-slot** artifact:
  whichever skill authors a file propagates the row into it under the
  **no-downgrade ratchet** — an existing `#N` is never replaced with
  `not published` — and only `dev-issue` resolves a disagreement between
  two artifacts.
- **`dev-explore` owns a separate documentation loop.** It owns
  `request.md`, `approaches.md`, `outline.md`, `sources.md`, `review.md`,
  and its manifest-listed documentation output, never implementation
  artifacts. Exploration slots have a `Workflow: dev-explore` marker,
  no issue binding, and cannot be passed into the code/commit chain.
  An explicit output directory grants documentation writes only, never
  application changes, configuration edits, or publishing.
- **The documentation theme is portable and complete.** Copy its assets
  recursively. Every generated HTML page supports system, light, and dark
  modes, accessible selection, and explicit storage-failure reporting.
  Palettes must remain readable in both themes and introduce no network
  or build dependencies.
- **`dev-review` is read-only** with respect to the codebase. It writes
  `review.md` and nothing else.
- **`dev-do` commits locally, never pushes, never opens a PR.** Its
  phase-commit protocol (owned paths → clean-index gate → `PENDING` log
  entry → path-limited commit → identity check → `COMMIT` log entry) is a
  safety mechanism. Do not loosen a step without replacing the guarantee it
  provides.
- **`AGENTS.md` writes are sentinel-scoped.** A worker skill may write
  `AGENTS.md` only inside the `dev-* github integration` sentinel block
  defined in `templates/AGENTS.template.md`, only as part of the prompt
  that resolved the value, and never staged.
- **`dev-issue` is the sole GitHub-issue writer** and the sole writer of an
  `Issue` binding *value*. `dev-request` / `dev-report` stamp the row only
  at seed time, and no skill ever downgrades a `#N` to `not published`.
- **`dev-pr-open` is the only skill permitted to `git push`, to open a PR,
  or to commit outside `dev-do`'s phase protocol** — and its single commit
  is path-limited to the resolved changelog file and requires explicit
  approval. `dev-do`'s prohibition is unchanged and is not to be relaxed.
- **The integration is off by default.** An absent `## GitHub Integration`
  section, or one whose `Enabled` row says `no`, means off — and
  `review.md` and `approach*.md` are never published. That prohibition is
  on the **files**: `plan.md`'s `Approach` metadata row and its
  `## Approach` section are `dev-plan`'s own prose and are published
  normally, both in `dev-issue`'s plan comment and in `dev-pr-open`'s PR
  body.
- **No worker skill names a GitHub label.** The stock-label defaults live
  only in `dev-setup`, which this file already exempts as the installer.
  `dev-issue` reads the mapping from the target's `AGENTS.md`; a "missing
  label" is a *recorded* label that no longer exists on the repository, so
  the name it offers to create comes from `AGENTS.md`, never from a skill.
  Guarded by § *Test* check 6.
- **No worker skill names a model id.** Which model a sub-agent runs is
  repo-specific, so it travels the `AGENTS.md` channel like every other
  repo-specific value. A worker skill classifies **its own roles** as
  reasoning or mechanical — that classification is a property of the loop
  and is the same everywhere — and then defers to the recorded policy for
  what each tier resolves to. An absent policy means `uniform`, which is
  the behavior every repo had before the policy existed. Guarded by
  § *Test* check 9. Role-based assignments and auto resolution follow
  `.agents\skills\dev-plan\references\model-assignment.md`; concrete
  choices remain in the target's `AGENTS.md`.
- **Delegation is justified, never reflexive.** A skill that fans out says
  what makes the work worth a separate context — independence, isolation,
  or size — and names a threshold below which it does the work in-process.
  `max_subagents` is a *concurrency* ceiling and cannot bound total spend;
  only a stated threshold can. A fan-out that re-reads the same small
  input into three contexts costs more than the pass it replaced.
- **Hand a sub-agent paths, not file contents.** Every named role reads
  `AGENTS.md`, its source artifact, and the code it needs from disk. A
  file pasted into a prompt is paid for once per sub-agent — three
  approach authors handed `AGENTS.md` carry it three times to save three
  reads — and it goes stale the moment the file changes underneath it,
  with no way for the agent to notice. The one exception is
  `dev-complete`'s authoring stage, which passes raw content because the
  artifact does not exist yet; it is documented there as an exception.
- **Route work proportionally without losing independence.** Settled
  maintenance stays with its direct owner and focused checks; bounded
  implementation uses phases and independent final review; contested
  architecture or requested alternatives use isolated authors and a
  judge. `dev-do` permits direct settled maintenance or verbatim edits,
  otherwise using an implementer. `dev-review` always uses a read-only
  reviewer role; its threshold decides one reviewer versus two, never
  review by the context that wrote the code. Extra review cycles need
  new material evidence, stated risk, or an explicit user request.
- **Readiness precedes expensive work.** Check only relevant prerequisites
  read-only before authors, tool-dependent planning probes, and
  implementation. Preserve index/owned-path gates. Record
  `readiness-blocked` separately from code failures; retry only changed
  prerequisites or new diagnostic evidence, never unchanged failures.
- **Contracts and resume identity are explicit.** Intake owns the short
  revisioned product contract and dated scope deltas. Downstream roles
  use the same revision. Compare repository/slot/stage, relevant inputs,
  baseline, status, and active owner before dispatch; reuse valid work
  and revise only affected sections, preserving execution history.
  Standalone execution checks source/plan agreement before any write or
  completion shortcut. Retired decisions require current owner evidence
  before source-only planning; retained files alone are not active scope.
- **Evidence is compact, not weaker.** Link durable receipts tied to
  relevant inputs, commands, toolchain, platform, time, results and
  limitations. Reuse only valid same-input evidence; required final
  gates and commit identity remain mandatory. Keep local diagnostics
  and aggregate telemetry private; do not activate the separate sealed
  handoff contract, invent cache settings, or change model policy here.
  Stale final evidence requires execution-owner final-only recovery,
  preserving phase history. Bug reports use repository-relative paths
  and safe service references, with marked privacy redactions in quoted
  evidence; exact sensitive locations stay in private diagnostics.
- **Prefer bounded built-in slots when their selection fits policy.**
  Use the discovery slot for discovery and the command-run slot for
  documented-command runs, but never let a built-in's default model
  override a resolved assignment.
  A named role earns its definition through a role brief and a tool
  restriction, not through a model pin.
- **A read-only role is enforced by its tool restriction wherever the
  harness can enforce one, not by asking.** `dev-approach-judge`
  carries no edit tool, and the reviewer roles carry none either. Never
  add one back to make a role "more useful" — the denial is the
  guarantee. Their shell access cannot distinguish `git diff` from a
  mutating command, so the read-only prose stays too. Where a harness
  cannot restrict a child's tools, its adapter says so, and the
  dispatcher brackets the role with a change-detection snapshot and reports
  any difference — a weaker guarantee, stated as one.
- **No worker skill or role brief names a harness-specific agent or
  tool.** A skill names a built-in **slot** or a named role; the
  adapter for the running harness names the agent, the dispatch
  control, and how a fresh context and the role's access are secured.
  A harness name in a skill body, outside a pointer to the adapters,
  is the same defect as a model id. The adapters, stubs, and wrappers
  are the only harness-specific files, and each harness reviews its
  own.
- **Skills are installed once.** `.agents/skills/` holds the only copy
  of every skill and role brief. A harness that cannot read it gets a
  stub that points there; no harness gets a second body.
- **`dev-setup` never stages, commits, or pushes,** and never edits a shared
  `.gitignore` in `exclude` mode.
- **`dev-setup` is never installed into a target repo.** Only the ten
  worker skills are, together with the stubs and role wrappers of each
  harness the target selected. The installer never ships itself, and
  neither does its stub.
- **`dev-complete` owns no artifact.** It orchestrates; every slot file is
  still written by the skill that owns it, dispatched as a stage. It never
  edits an artifact to fix a stage's work.
- **`dev-complete` defaults to `automatic`; `interactive` asks the user.**
  Automatic runs resolve questions into recorded assumptions. Interactive
  runs relay stage questions and confirmations with up to three justified
  options, one justified recommendation, and free-form responses. The
  owning stage records actual user answers separately from assumptions;
  awaiting an answer never spends a failure attempt. A blocker stops both
  modes: undocumented commands and unexplained failures are not preference
  questions. Every publish or duplicate hand-off offer still resolves to
  *decline*; neither mode changes ownership or safety gates.

---

## Commit conventions

- **Conventional commits**: `<type>(<scope>): <subject>` using `feat`,
  `fix`, `docs`, `refactor`, `chore`. Subject in the imperative, ≤ 72
  characters. Scope is optional but encouraged, and is normally the skill
  name (`feat(dev-setup):`, `docs(readme):`).
- **Attribute a commit to the harness that made it.** Use the
  co-author trailer the running harness supplies, if it supplies one,
  and no other harness's. This repository requires no session trailer;
  never invent a session identifier.
- One logical change per commit.
- **`dev-do` adds a conditional `Issue: #N` trailer** alongside any
  attribution trailer, when — and only when — the plan's `Issue` row names
  `#N`. An unbound slot, or a row reading `not published`, produces exactly
  the message it produced before that trailer existed.
- Agents **do not push** and **do not open pull requests** unless the user
  explicitly asks.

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

An **exploration slot** is separate from an implementation slot:

```text
scratch\<MMDD>-<##>\
  request.md           # dev-explore; Workflow: dev-explore
  approaches.md        # documentation shapes and selection
  sources.md           # source inventory and evidence map
  outline.md           # pages, sections, and question coverage
  review.md            # review of the current deliverable
  output\              # default; an explicit docs-only path is allowed
    README.md          # Markdown entry, or index.html for HTML
```

All exploration artifacts are owned by `dev-explore`. Its request records
the output manifest, progress, options, and cumulative delegation budget.
It never commits, including when the output directory is outside scratch.

- `<MMDD>` is the local date (zero-padded month + day); `<##>` is a
  zero-padded two-digit slot number.
- `scratch/` is **gitignored** (`/scratch/` in `.gitignore`). Nothing in it
  is ever committed.
- Because the slot is gitignored, **no plan phase may declare a `scratch/`
  path as an owned path.** `plan.md` is a control file that `dev-do` edits
  continuously and never stages or commits.

---

## Agent guardrails

- Read this file before proposing any build, test, or lint command. **Never
  invent a command.** If something you need is not documented here, say so
  rather than guessing.
- Subagents follow the **subagent model policy** recorded below.
- Do not add new linting, building, or testing tooling. This repository is
  markdown; it does not need a toolchain, and adding one is a scope
  violation.
- **A change to a skill here changes every repo that re-runs `dev-setup`.**
  Treat the blast radius accordingly: prefer the smallest edit that fixes
  the problem, and never make a worker skill assume a stack.
- When you change a worker skill, check whether `dev-setup`, `README.md`, or
  `templates/AGENTS.template.md` describe the behavior you changed, and
  update them in the same change.
- **Do not assume the running session sees a skill edit.** Whether it
  does depends on the harness. Say so when reporting a skill change,
  and tell the user to start a fresh session if the change has not
  taken effect.
- **Change a skill's `description` and its Claude Code stub together.**
  § *Test* check 15 fails otherwise.

### Subagent model policy

Every `dev-*` skill reads this policy before dispatch. Fanning-out skills
classify their roles by task and **reasoning** / **mechanical** tier.
**An absent or unreadable policy means `uniform`.** Resolve assignments
with `.agents\skills\dev-plan\references\model-assignment.md`; an unknown
policy or incomplete explicit assignment blocks rather than falls back.

| Setting | Value |
|-|-|
| Policy | role-based |
| Mechanical-tier model | n/a |

#### Role assignments

| Role | Selection |
|-|-|
| engineering | one of: claude:claude-opus-5-5, codex:gpt-6.2-sol |
| documentation | claude:claude-opus-5-5 |
| review | claude:claude-opus-5-5, codex:gpt-6.2-sol |
| default | inherit |

#### Providers

| Provider | Native harness | Dispatch from another harness |
|-|-|-|
| claude | Claude Code | the T3 host's `delegate_task` tool |
| codex | Codex | the T3 host's `delegate_task` tool |

Route by activity, not file type: editing a skill's logic is
engineering even though the file is Markdown; README and explanatory
prose are documentation. Planning and judging have no row and follow
their domain. Orchestration, discovery, and command execution inherit
the caller.

- **Engineering is one member per task.** Spread independent tasks
  across the pool; run them in parallel only when their owned paths do
  not overlap, otherwise serialize. Fix rounds stay with the member
  that did the work unless it is unreachable or stuck; record any
  reassignment and why.
- **Every review that runs gets both models**, each over the whole
  scope in a fresh context with no history from the implementing
  session, before findings are combined. One model in two roles does
  not count.
- **An unreachable model is reported, never replaced.** Outside a T3
  host there is no cross-provider mechanism: the engineering pool runs
  on its reachable member, and review blocks until the user grants an
  explicit exception.
- **A user override covers its stated scope only.**
- Briefs state the required behavior explicitly. Never offer a refusal
  or removal fallback for behavior that already works on the main
  development branch.

The four policies a target may record:

- **`uniform`** — every sub-agent runs the spawning agent's model
  configuration, whatever its role.
- **`tiered`** — a sub-agent in a **reasoning** role runs the spawning
  agent's configuration; a sub-agent in a **mechanical** role runs the
  recorded mechanical-tier model.
- **`role-based`** (alias **`role`**) — the target's role table matches
  the specific task, then engineering/documentation domain, then its
  required default. A `one of:` pool distributes a role: exactly one
  member runs each task. A bare list is review-only, and each listed
  model covers every required track independently, within existing
  budgets.
- **`auto`** — the harness selects through its documented mechanism;
  omission that merely inherits a fixed model does not qualify.

The role classification lives in the skills, not here: it is a property
of the loop and does not vary between repositories. Policy, model IDs,
supported options, and any role assignments belong here. Each fanning-out
skill carries its classification under `## Sub-Agent Model Tier`.
Configuration never changes an already-running caller, and
built-in defaults must not override its resolved selection.
