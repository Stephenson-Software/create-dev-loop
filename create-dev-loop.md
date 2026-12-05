# create-dev-loop

Creates a tailored `dev-loop` Claude skill for the current repository by exploring its structure, conventions, and tooling, then writing a ready-to-use skill file and registering it as a slash command.

**Identity:** the kind of skill that produces ready-to-use dev-loops on the first try, with every placeholder substituted from real evidence in the target repo.

---

## Steps

**Steps at a glance:** [1 — Identify](#1--identify-the-repository) ·
[2 — Explore](#2--explore-the-repository) ·
[3 — Write the skill file](#3--write-the-skill-file) ·
[4 — Fill in the placeholders](#4--fill-in-the-placeholders) ·
[5 — Register the skill](#5--register-the-skill) ·
[6 — Create a private GitHub repo](#6--create-a-private-github-repo-for-the-skill) ·
[7 — Record in a personal catalog](#7--record-the-skill-in-a-personal-catalog-optional)

### 1 — Identify the repository

Confirm the working directory is inside a git repository:
```bash
git rev-parse --show-toplevel
```

Set `REPO_ROOT` to that path. Derive a slug from the directory name (lowercase, hyphens) — this becomes the skill name: `<slug>-dev-loop`.

Check whether a skill already exists:
```bash
ls ~/local-skills/<slug>-dev-loop/ 2>/dev/null
ls ~/.claude/commands/<slug>-dev-loop.md 2>/dev/null
```

**If no skill exists**, set `MODE=fresh` and proceed to Step 2. All subsequent steps run.

**If a skill already exists**, ask the user to choose:

- **update** *(default)* — re-derive the skill from the current template and current repo state, producing a fresh skill file. Set `MODE=update`. Steps 2–5 run; Steps 6 (create GitHub repo) and 7 (record in the personal catalog) are skipped because those artifacts already exist.
- **overwrite** — re-derive and replace as in fresh generation. Set `MODE=overwrite`. Steps 6–7 still run, idempotently re-asserting the repo and registry entry.
- **cancel** — exit without changes.

Before proceeding in **update mode**, abort if the local skill directory has uncommitted changes:
```bash
cd ~/local-skills/<slug>-dev-loop && git status --porcelain
```
If the output is non-empty, stop and ask the user to commit or stash their edits — the update would otherwise overwrite in-progress work.

In **update mode**, after Step 4 completes, write the freshly generated content to a scratch file using the `Write` tool — not `>` shell redirection, which some harness sandboxes statically block even for files the same session just created (the same constraint the generated template's Phase 3 teaches its own children) — at `~/local-skills/<slug>-dev-loop/<slug>-dev-loop.md.new`. Use that path, inside the directory the generator already owns, rather than `/tmp`: out-of-repo scratch writes can be blocked even when in-repo `Write` calls succeed. **If the scratch write fails, abort the update and report the failure** — do not fall back to overwriting without having shown the diff; the diff is the only confirmation gate protecting the user's existing skill file.

Show the user a diff between the existing skill file and the scratch file *before* overwriting:
```bash
diff -u ~/local-skills/<slug>-dev-loop/<slug>-dev-loop.md ~/local-skills/<slug>-dev-loop/<slug>-dev-loop.md.new
```
Get explicit confirmation before replacing the file. After the file is replaced (or the update is declined), remove the scratch file: `python3 -c "import os; os.remove(path)"` (not `rm`, for the same sandbox reason).

---

### 2 — Explore the repository

Read the following files if they exist (skip silently if absent):

**Meta / guidance**
- `CLAUDE.md` — project-specific rules Claude must follow
- `CONTRIBUTING.md` — contribution workflow, branch naming, PR process
- `README.md` — project overview, build/run instructions

**Build and test**
- `pom.xml` — Maven (Java)
- `build.gradle` or `build.gradle.kts` — Gradle (Java/Kotlin)
- `package.json` — Node/npm/yarn
- `Cargo.toml` — Rust
- `Makefile` — any language
- `pyproject.toml` / `setup.py` / `requirements.txt` — Python
- `go.mod` — Go

**CI**
- `.github/workflows/*.yml` — identify which workflow runs tests and what the job is called; this is the status check that must pass before merging

**Documentation sources**
- Any file referenced in CLAUDE.md as a "source of truth"
- `docs/`, `USER_GUIDE.md`, `COMMANDS.md`, `CHANGELOG.md`, `CHANGELOG`, `HISTORY.md`
- In-code help output (e.g. `HelpCommand.java`, `src/cli/help.rs`, `cmd/help.go`)

**Issue and PR patterns**
- `.github/CODEOWNERS` — who reviews PRs
- PR template — PR body requirements. GitHub accepts any of these paths (on a case-sensitive filesystem only the exact spelling present will match, so check each):
    - `.github/PULL_REQUEST_TEMPLATE.md` / `.github/pull_request_template.md`
    - `PULL_REQUEST_TEMPLATE.md` / `pull_request_template.md` (repo root)
    - `docs/PULL_REQUEST_TEMPLATE.md` / `docs/pull_request_template.md`
    - `.github/PULL_REQUEST_TEMPLATE/` directory (multiple templates)
- Recent closed PRs: `gh pr list --state closed --limit 5` — infer title style, squash vs merge, reviewer patterns

**Code conventions**
- Look at 2–3 recent commits for message style: `git log --oneline -5`
- Check for a linter config: `.eslintrc*`, `rustfmt.toml`, `checkstyle.xml`, `.golangci.yml`, `ruff.toml`
- Check for a formatter: `prettier.config.*`, `spotless` in pom.xml

Compile findings into these answers before writing the skill:

| Question | Where to find it |
|----------|-----------------|
| What is the build command? | pom.xml / package.json / Makefile / README |
| What is the test command? | Same; also CI workflow `run:` steps. If the repo has no build system and/or no automated test suite (docs-only, config-only, single-template repos), record that explicitly — the `COMPILE_CMD` / `TEST_CMD` rows in the Step 4 table cover how the loop degrades |
| Is there a lint/format step required before committing? | Linter config files, CI workflow |
| What is the branch naming convention? | CONTRIBUTING.md or inferred from recent branches (`git branch -r`) |
| What merge strategy does the repo use? | Recent PR merge commits; GitHub repo settings if accessible |
| What are the documentation sources of truth? | CLAUDE.md; otherwise infer from doc files present |
| Are there specific code patterns to follow? | CLAUDE.md; otherwise infer from source |
| Who reviews PRs? | CODEOWNERS; recent PR reviewers via `gh pr list --state closed` |
| What permission/config system is used? | Language-specific (plugin.yml, manifest, etc.) |
| Is there a changelog convention? | CHANGELOG.md format (Keep a Changelog, etc.) |
| What status check must pass before merge? | CI workflow name + job name |
| What is the external anchor for self-review? | `.github/workflows/` → label "CI"; `CLAUDE.md` "Testing changes" section → label "manual validation"; otherwise default to running the project's test command locally (see `EXTERNAL_SIGNAL_LABEL` / `EXTERNAL_SIGNAL_CMD` in the Step 4 substitution table) |
| What is this skill's identity? | CLAUDE.md tone, CONTRIBUTING.md priorities, recent PR descriptions, repo README pitch — infer what failure mode the project cares most about and frame the identity to reject it (see Step 4 substitution table for the `IDENTITY` row) |

---

### 3 — Write the skill file

Create `~/local-skills/<slug>-dev-loop/<slug>-dev-loop.md` using the template below, substituting all `{{placeholders}}` with findings from Step 2. Remove any section that does not apply (e.g. no changelog → remove changelog row from doc check table).

```markdown
# <slug>-dev-loop

<!-- template-version: {{TEMPLATE_VERSION}} -->
<!-- generated-at: {{GENERATED_AT}} -->

Autonomous iterative development loop for {{PROJECT_NAME}}.

**Identity:** the kind of skill that {{IDENTITY}}.

**Working directory:** {{REPO_ROOT}} (resolved at runtime — see Phase 1; do not assume this literal path exists)
**Project repo:** {{GITHUB_OWNER}}/{{GITHUB_REPO}}
**Skill repo:** {{SKILL_REPO_OWNER}}/<slug>-dev-loop (issues for self-audit findings go here)
{{#if CLAUDE_MD}}**Project guidance:** read `CLAUDE.md` at the start of each cycle if context is cold.{{/if}}

---

## Full cycle

---

### Phase 1 — Triage

**Resolve the working tree before `cd`** — never assume a hardcoded absolute path exists on every machine/container (the first action of the cycle must not fail because the configured path is absent). Resolution order: explicit env var → configured path → a detected clean clone → fresh clone.

\`\`\`bash
# Resolve REPO_ROOT: ${{REPO_ENV_VAR}} if set & present > the configured path > a clean clone whose
# origin matches {{GITHUB_OWNER}}/{{GITHUB_REPO}} (prefer no uncommitted changes; skip /mnt/ user copies) > fresh clone.
if [ -n "${{REPO_ENV_VAR}}" ] && [ -d "${{REPO_ENV_VAR}}" ]; then
  REPO_ROOT="${{REPO_ENV_VAR}}"
elif [ -d "{{REPO_ROOT}}" ]; then
  REPO_ROOT="{{REPO_ROOT}}"
else
  REPO_ROOT=""
  for d in ~/local-skills/* ~/* ~/*/*; do
    [ -d "$d/.git" ] || continue
    case "$d" in /mnt/*) continue;; esac
    git -C "$d" remote get-url origin 2>/dev/null | grep -q "{{GITHUB_OWNER}}/{{GITHUB_REPO}}" || continue
    REPO_ROOT="$d"; [ -z "$(git -C "$d" status --porcelain)" ] && break
  done
  [ -z "$REPO_ROOT" ] && { REPO_ROOT="$HOME/{{GITHUB_REPO}}"; git clone https://github.com/{{GITHUB_OWNER}}/{{GITHUB_REPO}}.git "$REPO_ROOT"; }
fi
cd "$REPO_ROOT"
git checkout {{DEFAULT_BRANCH}} && git pull
gh pr list --state open
gh issue list --state open
git log --oneline -10
\`\`\`

**Check for open PRs from previous cycles first.** If any open PR exists, decide before doing anything else:
- **Check for a stuck mid-revert first.** If the PR's {{EXTERNAL_SIGNAL_LABEL}} is red on the final run *and* the HEAD commit message starts with `TEMP:` (the fallback-ladder rung 1 marker in Phase 4), do not treat this as ordinary red {{EXTERNAL_SIGNAL_LABEL}} — a prior session was killed mid-ladder between pushing the temporary revert and restoring the fix. Read the `TEMP:` message for the verified-good SHA it names, `git reset --hard <that-sha>` and force-push to restore the fix, confirm {{EXTERNAL_SIGNAL_LABEL}} is green again, then continue triage as normal.
- If the PR is still valid ({{EXTERNAL_SIGNAL_LABEL}} green, no conflicts), **first confirm a Phase 4 self-review was actually posted** (a carried-over PR from a prior cycle may never have completed it). If none is recorded, perform the Phase 4 self-review now ({{EXTERNAL_SIGNAL_LABEL}} must be green first) before jumping to Phase 5. Otherwise jump to Phase 5 to re-poll for review.
- If the PR is stale or conflicted, close it with a comment explaining why, then proceed with triage.
- **If the open PR was authored by a concurrent session/another author** (not this loop), do not misread "don't open a new PR" as "do nothing": adopt it — bring it current with `{{DEFAULT_BRANCH}}`, re-run full {{EXTERNAL_SIGNAL_LABEL}}, review, and merge if green (or close it with a reason). Under a `git worktree` workflow the main checkout stays on `{{DEFAULT_BRANCH}}` to avoid colliding with the other session's tree — see the concurrent-session entry in Edge cases for where the worktree must live, and why a headless dispatch should not create one at all.

Do not open a new PR while one is already open against the same repo.

**Establish whether a merge path exists.** Before selecting work, check whether {{EXTERNAL_SIGNAL_LABEL}} is *capable* of being green here — a required check that has never passed on `{{DEFAULT_BRANCH}}` is a different condition from one that is red on this branch, and only the first makes every cycle terminate in a hand-off regardless of the change's quality:
\`\`\`bash
gh run list --branch {{DEFAULT_BRANCH}} --limit 20
# then, for any workflow with no success above:
gh run list --workflow <workflow-file> --branch {{DEFAULT_BRANCH}} --limit 50 --json conclusion
\`\`\`
If a required workflow shows no successful run in its whole recorded history on `{{DEFAULT_BRANCH}}`, record the repo as **structurally red** for that workflow, together with the cause (absent credentials, an unset secret, an unavailable license) and any issue tracking it. This is a fact about the repository, not about the change — establishing it once at triage is what lets Phase 4 assess per-job signal and Phase 8 name the blocking condition, instead of rediscovering it at the merge gate every cycle.

**Check whether `{{DEFAULT_BRANCH}}` is red right now.** A workflow that succeeds routinely can still be failing at the moment, and the structurally-red check above does not catch that, because the workflow *has* passed before. Read the most recent run of each required workflow in the same `gh run list --branch {{DEFAULT_BRANCH}}` output. If the latest run of a required check on `{{DEFAULT_BRANCH}}` failed, that breakage is this cycle's work and outranks the open-issue backlog — or, where the cause is outside anything this loop can change, file or link an issue for it and treat it as a blocking condition the same way Phase 8 treats a structurally-red anchor. While it stands, every PR inherits the red check, so the Phase 4 external anchor says nothing about the change under review. Before editing anything, run the Phase 3 verify commands once on an unmodified `{{DEFAULT_BRANCH}}` as a baseline, even when `{{DEFAULT_BRANCH}}` is green. A failure first seen after editing cannot be told apart from one the edit caused, and the cycle will spend turns proving it did not.

**Close stale-open issues first.** Check whether any open issues were resolved by
recent PRs but not yet closed. Cross-reference `git log` against open issue titles:
\`\`\`bash
gh-post issue comment <number> -R {{GITHUB_OWNER}}/{{GITHUB_REPO}} --body "Resolved in PR #<n>."
gh issue close <number>
\`\`\`

Scan for improvements not yet tracked:
{{SCAN_CHECKLIST}}

**Before filing each issue**, verify every claim against source:
- Method names/call sites — grep to confirm existence and behaviour
- "X doesn't exist" — read the file to confirm the absence
- Example output — trace through code to confirm it is realistic

**After filing a batch of issues**, second-pass each one:
- Title accurately describes what the body says
- Every claim in the body still holds after re-reading the source

**Classify harness-blocked operations up front.** Before selecting work, flag any issue whose fix requires an operation the harness/auto-mode classifier denies — so it is recognized at triage rather than failing mid-implementation. In particular, **editing agent-loaded config (`CLAUDE.md`) and registering/initializing an external submodule (`git submodule add` from another org) require explicit, separate user authorization** — surface such issues to the user instead of attempting them. Never remove a path while `CLAUDE.md` still references it (that creates the very doc drift Phase 7 guards against). Treat these like the data-volume rule: a known up-front classification, not a mid-cycle surprise.

**Record skip reasons.** Any open issue that exists at triage time but is not picked for this cycle's work must have its skip reason recorded — either in the PR body of whatever this cycle does pick, or as a comment on the skipped issue. The point is auditability: a human (or a later self-audit) can see which issues were intentionally deferred and why, rather than reading silence as a value judgment. Per RESEARCH.md §7, LLM-based issue triage is a useful first-pass filter but not a final decision — surfacing the filter's reasoning preserves human oversight. **Exception — externally-directed cycles** (`/<loop> on <PR/issue/target>`): the entire untouched backlog is deferred for one self-evident reason (the cycle was scoped to the given target). Record that **once** in the groomed/created PR body or review — do **not** mass-comment skip reasons on unrelated issues (that spams contributors).

---

### Phase 2 — Work selection

Choose 0–3 issues to implement as a coherent PR:

- **0** if all open issues are blocked or too large — note why and skip to Phase 9.
- **1–2** is the default. Prefer issues that touch the same subsystem or naturally
  complement each other.
- **3** only when all three are small and clearly independent.

When issues have a dependency relationship, implement the foundation first.

**Tiebreaker rule.** When choosing between issues of comparable scope and no dependency relationship, bias toward (in descending preference): documentation fixes → CI/build fixes → small refactors → bug fixes → performance work. Per RESEARCH.md §2, autonomous-agent PRs merge at substantially higher rates for the earlier categories. This is a soft tiebreaker, not a hard exclusion — a clearly-scoped bug fix is still better than no progress, and coherent-batch grouping still takes precedence when it applies.

**Early-cycle bias.** For the first 3–5 cycles after a new dev-loop skill is generated for a repo, weight the tiebreaker more strongly toward documentation and build fixes — the agent has minimal prior context for harder work. Once the loop has shipped several cycles successfully, the bias relaxes. This is a preference, not a rule; an explicit user instruction overrides it.

Include `Closes #N` in the PR body for each resolved issue so GitHub auto-closes on merge.

**Alternative cycle work modes.** Implementing issues is the default unit of work, but a cycle may instead be devoted to one of the two stages below. Both are **first-class outcomes** (not filler) and produce a normal PR through Phases 4–8. Prefer them when the open-issue backlog is thin, blocked, or all human-gated — a cycle that tightens the docs or hardens the test suite is real progress. They also rank high on the tiebreaker (documentation review sits with "documentation fixes"; test expansion just below it; see RESEARCH.md §2), so favor them over speculative feature work.

#### Stage A — Documentation accuracy review (sweep)

Sweep the documentation for drift against the *actual source*, independent of any recent change — the proactive, repo-wide complement to the PR-scoped check in Phase 7. Go through every documentation source of truth (the Phase 7 table) and verify each claim against the code, config, or commands it documents. **Verify against source, never memory.**

- Fix drift **in the docs**. If the *code* is what's wrong (the docs describe the intended, correct behavior), do **not** silently change code under a docs cycle — file an issue and leave it for an implementation cycle.
- Respect the Phase 3 scope ceiling. If drift is large, fix the highest-value subset this cycle and file an issue enumerating the rest.
- If a complete sweep finds **no** drift, say so explicitly and fall back to another work mode — an empty docs PR is not an outcome.

#### Stage B — Unit-test expansion (functionality confidence)

Add tests to under-covered, behavior-bearing code to lock in current correct behavior and create regression guards (RESEARCH.md §3). The goal is **confidence**, not a coverage percentage. If the project has no automated test suite, this stage does not apply — pick another work mode.

- Target, in order of preference: core/domain logic with **no** existing test, then entry points (command/handler/controller classes) whose logic is untested, then the remaining behavior-bearing code. Find candidates by comparing the source tree against the existing test files and looking for behavior-bearing units with no mirror.
- Follow the test framework, location, and mocking conventions already established in Phase 3 and in sibling tests (read 2–3 neighbors first). **No real network or database calls** — mock collaborators. Where logic runs inside a scheduled or async callback, capture and invoke that callback so the real logic is exercised, rather than only asserting it was scheduled.
- **Characterization, not change.** These tests must assert the code's *current* behavior. If writing one reveals an apparent bug, do **not** change production code under a test-expansion cycle — document the current behavior (or mark the test skipped with a reason), file a bug issue, and leave the fix to a separate cycle. Never weaken an existing assertion to make a new test pass.
- **Prove each guard can fail.** For at least one new test per target, temporarily make a small, plausible change to the production code it characterizes (flip a comparison, drop a branch, loosen a match), confirm the test **FAILS**, then restore with `git checkout -- <file>` and confirm it passes. A new test that survives every plausible mutation — an assertion on a value the fixture never varies, an "empty result" check on a path that never produces one — is not a regression guard: strengthen its fixture or drop it. Never commit the mutation. This is scored as **Tests-mutation** in the Phase 4 rubric.
- Scope one cohesive class/area per cycle, within the Phase 3 scope ceiling.

\`\`\`bash
git checkout -b {{BRANCH_PREFIX}}/<short-description>
\`\`\`

**Plan summary (re-read at the start of Phase 3).** Before exiting Phase 2, write a compressed plan in this shape:
- **Work in scope:** the issues (`#N`, `#M`, …), or `Stage A — documentation accuracy sweep`, or `Stage B — unit-test expansion (<target class/area>)`.
- **Branch:** `{{BRANCH_PREFIX}}/<name>`
- **Files I expect to modify:** path, path, ...
- **Invariants to preserve:** tests pass, no new placeholders without table rows, no fenced code blocks unescaped, etc. (project-specific invariants from CLAUDE.md)

Phase 3 begins by re-reading this summary. The point is to ground the implementation in a tight statement rather than the full accumulated triage transcript — per RESEARCH.md §4, context rot degrades performance even when the window isn't full.

---

### Phase 3 — Implementation

**Localization verification.** Before writing any code, list the files this PR intends to modify and verify each one:

1. **Confirm the file exists.** `test -f <path>` or `ls <path>`.
2. **Confirm the surface area is present.** For each file, grep for the symbol, heading, config key, or behavior named in the issue. If the issue says "the `validatePermission` method swallows the exception", run `grep -n 'validatePermission' <path>` and confirm the named entity is present. If it isn't, stop and re-triage — the localization is wrong and editing here would produce a misfire.
3. **Confirm the issue's behavioral claims, not just the symbol's existence.** For each behavior the issue asserts ("X bypasses the permission check", "Y defaults to Z"), read the surrounding code path to the point where the behavior would actually be observable — for a permission node, that means reading past the branch that consults it to whatever check runs *next*. If the issue's description and the source disagree, **the source wins**: implement/document what the code does, and file a separate issue for the discrepancy. Never paraphrase an issue body into documentation without this confirmation.

This catches the dominant agent failure mode on uncontaminated benchmarks: finding the right file to edit, not the patch itself (RESEARCH.md §3). Step 3 closes a narrower gap in the same failure mode: an issue can pass its own filing-time verification ("this symbol exists and is checked here") while still misdescribing what happens *after* the check — cheap to verify existence, expensive to verify consequence.

{{#if CODE_PATTERNS}}
Follow project conventions:
{{CODE_PATTERNS}}
{{/if}}

Universal rules:
- **Match sibling structure.** Before creating a new file in a directory, read the section headers / structure of every existing file in the same directory and conform to the established pattern. Example: `grep "^##" path/to/dir/*.md` for docs, or read 2–3 neighboring source files for code.
- **Rename siblings together.** When renaming a heading or identifier that is part of a parallel pair or series (e.g. `Required X` / `Optional X`, `loadConfig` / `saveConfig`), scan for the siblings and rename them in the same commit.
- **Scratch-file handling in a sandboxed harness.** When a step needs a scratch file for inspection or transformation (not a project source file — e.g. redirecting `git show` output for byte-level inspection, or a throwaway helper script), prefer the `Write` tool over `> file` shell redirection, and prefer `python3 -c "import os; os.remove(path)"` over `rm` to clean it up afterward. Some harness sandboxes statically block plain `>` redirection and `rm` outright — even for files the same session just created inside the working directory — while `Write` and `os.remove` are not pattern-matched the same way. Where the scratch file is untracked and sits inside the git working tree — the common case, since the canonical use is a PR or issue body drafted with `Write` and passed to `gh … --body-file` — `git clean -f <path>` is a third cleanup form that succeeds where a bare `rm <path>` is blocked, and is a more native fit than shelling out to Python. Preview it with `git clean -n <path>` first, and name the single path this session itself created — never a bare `git clean -f` or a directory, which would also delete untracked files this run knows nothing about. The same blocking applies to scratch **directory trees** (e.g. an isolated tool-home created to work around a lock-file issue): use `python3 -c "import shutil; shutil.rmtree(path)"` instead of `rm -rf`. Creating such a tree at all may be unavailable — some sandboxes block `mkdir` (and therefore `git clone` into a fresh subdirectory) even for paths *inside* the allowed working directory — so keep scratch work to individual files written into the existing tree rather than a new directory.
- **Name every scratch file uniquely per repo and per cycle.** Use `<repo>-<branch>-pr-body.md`, never a generic `pr-body.md` — the harness scratchpad is shared between concurrently running dev loops, so a colliding name is overwritten silently, with no error to notice and another repo's content left in the file. Write the file immediately before the command that consumes it, and treat it as consumed once used rather than as durable state; where a body has to survive a wait, re-verify what was actually published (`gh pr view <number> --json body`) instead of trusting the file.
- **Avoid command substitution in Bash tool calls.** Some harnesses' command classifiers reject `$(...)` outright, so a prescribed `--body "$(cat <<'EOF' ... EOF)"` or `git commit -m "$(cat <<'EOF' ... EOF)"` can fail before ever reaching the shell. Compose long bodies (PR comments, commit messages, issue bodies) with the `Write` tool to a scratch file and pass them by file instead — `--body-file` (`gh pr comment`, `gh issue create`) or `-F` (`git commit`) — as done in Phase 4 step 5 and Phase 6. Likewise prefer separate `grep` invocations over `\|` alternation, which some classifiers flag as an expansion. The same classifiers can reject **any** shell variable expansion (`for x in ...; do cmd $x; done`) and `$`-anchored `sed`/`awk` programs. Prefer one `gh ... --json <fields> -q '<jq filter>'` call over a shell loop of per-item `gh` calls: the filter runs inside `gh`, so the classifier never sees a variable.

Write or update tests for every change (and see Stage B in Phase 2 when the *whole cycle* is dedicated to expanding coverage of existing functionality):
{{TEST_GUIDANCE}}

Verify the build is clean:
\`\`\`bash
{{COMPILE_CMD}}
{{TEST_CMD}}
{{#if LINT_CMD}}{{LINT_CMD}}{{/if}}
\`\`\`
{{#if VALIDATION_NOTE}}{{VALIDATION_NOTE}}{{/if}}

Fix all failures before proceeding. Never skip tests or bypass hooks.

**Confirm the anchor actually executed tests.** A zero exit status is not evidence that anything ran: `./gradlew test` prints `BUILD SUCCESSFUL` on `:test NO-SOURCE`, and the pytest/npm equivalents exit 0 on "no tests ran" or an empty match. Read the output for an executed-test count before recording a PASS. Where zero tests ran, the green verifies nothing and must never be reported as "tests pass" — say so plainly, and treat an executed-test count from `{{TEST_CMD}}` as this repo's real gate rather than the count-free banner.

**Formatting is scoped to changed files.** Run any formatter against **only the files you changed** (e.g. `black <changed files>` / `autoflake --in-place <changed files>`), not a tree-wide script — a whole-repo reformat pulls unrelated files into the PR and violates the Scope rule below. If you do run a tree-wide formatter, only `git add` files in this PR's scope and `git checkout --` any unrelated files it touched. Pre-existing formatting drift lands as its own formatting-only sweep, never smuggled into a feature/fix PR. (Such scripts may not be executable in the checkout — invoke as `bash format.sh`.)

**Git-staging hygiene.** Stage by name — **never** `git add -A` or `git add .`. The harness writes `.claude/` state (e.g. `scheduled_tasks.lock`) into the tree while the loop runs, and the project `.gitignore` may not cover it; a blanket add leaks harness state into the project repo (and the classifier blocks the `git rm --cached` cleanup as scope-escalation). After staging, run `git status` and confirm no `.claude/` entries are staged before committing.

**Scope ceiling.** Before pushing, check the cumulative net diff for this cycle:
\`\`\`bash
git diff --stat origin/{{DEFAULT_BRANCH}}
\`\`\`
Count the soft ceiling against **non-test net LOC**. If non-test changes exceed **~400 net LOC** or the PR modifies more than **~10 files**, stop and rescope: either drop one of the batched issues from the PR, or split the remaining work into a follow-up PR. **Exception:** if you are over the soft ceiling *only* because of (a) test code or (b) a dependency-coupled issue that cannot be split without leaving an unused component (e.g. an endpoint that requires its own hashing service), proceed but state the overage and the reason in the PR body and self-review. Hard stop unchanged at **~800 LOC** or **~20 files** — at that size, agent PRs fail to merge at substantially higher rates (RESEARCH.md §2).

**Implementation summary (re-read at the start of Phase 4).** Before pushing, write a compressed implementation summary:
- **Files actually modified:** path, path, ...
- **Commit summary:** one line per commit
- **Test/validation result:** PASS / FAIL — name the command that produced the verdict and how many tests it executed
- **Open carryovers:** anything in scope that wasn't done and why (becomes input for Phase 9)

---

### Phase 4 — PR

**Before pushing, verify each `Closes #N`.** For every issue number you plan to reference, run `gh issue view <N>` and confirm the title and body match what this PR does. Numbers carried forward from earlier session context or from summarized prior cycles are a common source of wrong-issue auto-closes — if a referenced issue describes unrelated work, omit the `Closes` reference and either file a new issue or note `No tracking issue — gap found during triage.` in the PR body.

**Then check the other direction: every closing keyword in the body must be meant.** GitHub's closing-keyword parser does not understand negation, so `Does not close #42`, `This doesn't fix #17`, and `not resolved by this PR: resolves #9` all still close the issue on merge. The issue then drops out of the next cycle's triage while the PR body reads as though leaving it open was deliberate. The keywords are `close`/`closes`/`closed`, `fix`/`fixes`/`fixed`, and `resolve`/`resolves`/`resolved`, matched case-insensitively and with or without a colon. Write one directly before an issue reference only when this PR genuinely closes that issue. To mention an issue without closing it, use the bare reference (`#42`) or a non-keyword phrase such as "tracked separately in #42" or "out of scope for this PR: #42". Before `gh pr create`, and again after any later edit to the body, read every keyword-plus-reference pair in the body and confirm each one is an intended close.

**Verify forward references too.** The checks above cover issues that already exist. A PR body can also promise an issue that does not exist yet — "a follow-up issue has been filed", "deferred to a separate issue" — and Phase 1's "Record skip reasons" instruction actively produces such promises. If the session is interrupted between writing the body and filing the issue, the PR reads as though the work is tracked when nothing tracks it. File every follow-up issue the body promises **before** writing the body, and cite it by number (`filed as #N`), never by an unverifiable phrase. Before pushing, run `gh issue view <N>` on every `#N` the body mentions, not only the ones under a closing keyword. Deferred work described without a number to point at cannot be audited later.

**Session tools.** Where `pr-wait`, `pr-land` and `gh-post` are on `PATH` (`command -v pr-wait pr-land gh-post`), use them instead of the raw `gh` steps they replace; where they are absent, run the `gh` fallback shown beside each. `gh-post` wraps `gh pr create`, `gh pr comment`, `gh issue create` and `gh issue comment`: it refuses first-person prose and appends the sign-off and attribution, so bodies are written in passive voice and never carry a hand-typed sign-off. `pr-wait` blocks until every check on the PR head is terminal and prints one verdict line (`PASS`, `PASS-LOCALCI`, `FAIL`, `BILLING`, `NO-CHECKS`, `TIMEOUT`); on a private repo whose hosted jobs are refused for billing it prints the `localci` command to run instead of waiting. `pr-land` is the mechanical merge gate (head branch, head SHA, every check pass/skipping or `localci` success, `--match-head-commit`). It is the gate, **never the permission**: whether this loop may merge at all is still decided by Phase 8's rules.

\`\`\`bash
git push -u origin {{BRANCH_PREFIX}}/<short-description>
# compose the body with the Write tool to a uniquely-named scratch file first (Phase 3 scratch-file rule)
gh-post pr create -R {{GITHUB_OWNER}}/{{GITHUB_REPO}} --head {{BRANCH_PREFIX}}/<short-description> --title "..." --body-file <scratch-file-path>
# without gh-post: gh pr create --title "..." --body-file <scratch-file-path>
\`\`\`

PR body must include:
- Summary bullet points (what changed and why)
- Test plan checklist
- `Closes #N` for each resolved issue

{{#if REVIEWER}}
Request a review:
\`\`\`bash
gh pr edit <number> --add-reviewer {{REVIEWER}}
\`\`\`

If the command errors (reviewer not configured), proceed directly to the self-review below.

{{/if}}
Perform a self-review. This step is anchored on external signals ({{EXTERNAL_SIGNAL_LABEL}}, the rubric below) rather than free-form judgment — empirical findings show LLM self-critique without an external signal is unreliable and can regress quality (see RESEARCH.md §1, §5).

1. **Wait for {{EXTERNAL_SIGNAL_LABEL}} to be green.** This is the external anchor for the rubric below; without it, the rubric is just opinion.

{{EXTERNAL_SIGNAL_CMD}}

   If it fails, fix the underlying issue, push, and re-confirm. Do not start the rubric until {{EXTERNAL_SIGNAL_LABEL}} passes.

   **If the anchor cannot run** because the tool/interpreter is absent or broken in the environment (docker not installed; bare `python` resolving to 2.7; a venv-less interpreter with no pytest; `./gradlew` dying on a sandbox file-lock; the session sandbox restricts filesystem/tool access to only the target repo's own working directory — common in gardener-dispatched sessions), do **not** claim it green and do **not** burn the cycle trying to fix the sandbox. Flag it **UNVERIFIED** and gate on scope: if the PR modifies files the anchor would have validated, the anchor is required — mark UNVERIFIED, do not auto-merge, and hand to CI/a human with the tool (prefer the CI check on the exact PR head SHA as the real anchor where local execution is blocked). If the PR touches none of those files (e.g. docs-only), record UNVERIFIED-not-applicable and continue, stating it in the self-review and PR body. **A path-restricted sandbox can block more than reads outside the allowed root:** creating a *new* directory can be blocked even *inside* the allowed working directory (`mkdir`, and therefore `git clone` into a fresh subdirectory), so "clone a fixture into a scratch subdirectory and run the anchor there" is not a reliable workaround — only writing individual files into the already-existing tree dependably succeeds. Take the UNVERIFIED gate rather than engineering around the sandbox. Capability-check any named interpreter before relying on it (e.g. `<py> -c "import pytest"`) and prefer the project's own venv.

   **Green CI is not verification when CI's scope excludes the changed files.** If this PR changes code the CI structurally cannot execute (platform-specific scripts — `.ps1`/`.bat`/`.command`, installer configs, OS-gated shell paths), a green run does **not** verify those files. State the no-automated-coverage gap in the PR body (and CHANGELOG), lean harder on adversarial hand-review of that code, and recommend a real-platform smoke test before merge — never let a green run on the *other* language imply the script was tested.

   **A structurally-red anchor is not a verdict on this PR.** Where Phase 1 recorded a required job that has never succeeded on `{{DEFAULT_BRANCH}}`, do not read the aggregate red as one blocking signal — assess each failing job separately. A job carries **no signal** for this PR when all three hold: its failure reproduces identically on `{{DEFAULT_BRANCH}}`, its cause is environmental (absent credentials, an unset secret, an unavailable license) rather than anything in the diff, and the diff touches nothing that job would have exercised. Quote the base-branch failure and the failing step to establish each. A no-signal job is not counted as blocking — but it is not verification either: score the {{EXTERNAL_SIGNAL_LABEL}} rubric item from the jobs that *do* carry signal, mark the rest **UNVERIFIED** under the same scope gate as an anchor that cannot run, and state both in the self-review and PR body. A job red for any other reason — including one whose failure the diff could plausibly have caused — is an ordinary failure and blocks as usual.

2. **Read the full diff:**
   \`\`\`bash
   gh pr diff <number>
   \`\`\`

3. **Run the self-review rubric.** Score each item PASS or FAIL with a one-line justification grounded in the diff or a command output — not in judgment. Frame this adversarially: assume FAIL unless you have direct evidence of PASS. Treat an all-PASS result as suspicious; a reviewer expects you to find at least one issue.

   Universal rubric:
   - **Scope:** every file modified is necessary for one of the issues in `Closes #N` (no unrelated formatting, renames, or comment churn).
   - **Tests-new:** every new public method/function has at least one test that exercises it.
   - **Tests-fix (empirical, not judged):** for each bug fix, temporarily revert the fix, run the new/changed tests and confirm they **FAIL**, then restore the fix and confirm they **PASS**. By the time this item is reached the fix is normally already committed — Phase 3 commits it and Phase 4 has pushed the branch and opened the PR — so the working tree is clean and the **checkout form is the default**: `git checkout origin/{{DEFAULT_BRANCH}} -- <src files>` to revert, `git checkout HEAD -- <src files>` to restore. Revert to the **merge base** (`git merge-base HEAD origin/{{DEFAULT_BRANCH}}`) rather than the branch tip wherever `{{DEFAULT_BRANCH}}` has moved on since the branch was cut, so the experiment isolates this PR's change instead of also pulling in whatever else landed meanwhile. Reach for `git stash push -- <src files>` / `git stash pop` only in the rarer case where the fix is genuinely still uncommitted. **Confirm the revert actually changed the tree** (`git status --porcelain`, or `git diff --stat`) before trusting either half of the result: `git stash push` on a clean tree saves nothing and reports success, the check then runs against the *unmodified* (fixed) tree and passes, and `git stash pop` fails with `No stash entries found` — scored naively that sequence reads as "reverted, still passed → false negative in the test" when in fact nothing was ever reverted. A regression test that still passes with the fix *genuinely* reverted is a real false-negative (common when the "after" state is indistinguishable from the "before") — use distinct/sentinel data so the failure is observable. Do not score this from reasoning alone. When the local anchor cannot run (see UNVERIFIED above), use the fallback ladder below instead of skipping this item.
   - **Tests-mutation (empirical, not judged):** for a Stage B (unit-test expansion) PR, which has no fix to revert, at least one new test per target was shown to **FAIL** against a temporary, plausible mutation of the code it characterizes and to pass again once the file was restored (Phase 2 Stage B). Name the mutation and the tests it failed in the self-review. Do not score this from reasoning alone; score N/A for PRs that add no characterization tests.
   - **Sibling structure:** every new file matches the section/structure conventions of its directory siblings (Phase 3 rule).
   - **Sibling renames:** every renamed identifier in a parallel pair/series has its siblings renamed in the same commit (Phase 3 rule).
   - **Docs:** every row in the Phase 7 documentation sources-of-truth table reflects the new behavior. **Perform Phase 7's table pass now, here, before scoring this item** — it is the only way the score is grounded in a check rather than in judgment, which the rubric's own framing forbids. Fix any row that is wrong, commit it onto this PR, and score from the completed pass; record in the self-review comment which rows were checked and which were corrected. Phase 7 then reduces to a re-check of whatever Phases 5–6 changed.
   - **Visuals:** if the diff changes anything a README image depicts (UI layout, colours, rendering, on-screen or terminal output), the affected images are regenerated from the project's own current output in this PR — list the README's image references (`grep -Eo '!\[[^]]*\]\([^)]+\)|<img [^>]*src="[^"]+"' README.md`) and confirm each depicted surface the diff touches has its file in `git diff --name-only origin/{{DEFAULT_BRANCH}}...HEAD`. Never substitute a mockup; look at every regenerated image before committing (no secrets, emails, real user/player names, IPs). Score N/A when the diff changes nothing visible. A project with visible output but no README visual at all is a gap to file as an issue, not a FAIL on this PR.
   - **Issue resolution:** every `Closes #N` issue's named surface area is actually changed; no issue is partially resolved while claiming closure.
   - **Closing keywords:** every closing keyword followed by an issue reference in the PR body (`gh pr view <number> --json body`) names an issue this PR fully resolves, and no negated phrase ("does not close #N", "doesn't fix #N") appears. Quote each keyword-plus-reference pair found in the self-review.
   - **{{EXTERNAL_SIGNAL_LABEL}}:** the external anchor is green on the PR head (re-confirms step 1).

   **Tests-fix fallback ladder when the local anchor cannot run.** The revert-and-run experiment above needs a live local anchor. CI on the fixed tree alone cannot substitute for it — CI only ever runs the *fixed* state and can never reproduce the reverted half. Enter this ladder **only** when the tool/interpreter itself is unavailable or broken (the UNVERIFIED case above), so that no local technique can execute. A failure of one git mechanism is not that condition: if `git stash` refuses (a clean tree, a dirty tree, submodule state) but `git checkout` works — or the reverse — that *is* the experiment above via a different mechanism, so score Tests-fix from it directly and do not enter the ladder.
   1. **CI-based temporary revert.** Push a commit that reverts only the production fix while keeping the new/changed tests, with a commit message that makes recovery undoable by a future session without investigation, e.g. `TEMP: revert <fix-commit-sha> to prove regression tests fail — MUST be reverted before merge, see <verified-good-sha>`; confirm CI goes **red** naming exactly the new regression tests; then `git reset --hard` back to the verified fix commit and force-push, confirming CI goes **green** again. Strongest available substitute — costs two CI round-trips and leaves a real broken commit on the branch until the reset completes, so do not leave a session mid-ladder (see Phase 1's orphaned-PR handling). Requires an automated remote signal, so this rung is unavailable where {{EXTERNAL_SIGNAL_LABEL}} names a manual checklist rather than CI.

      **Entry condition — do not use rung 1 under a headless or timeout-bounded dispatch.** Rung 1 is only safe when the session is certain to survive both round-trips. Where no human is present and the run may be killed at any point (`gardener tend` and equivalents — the same condition the autonomous-batch rule in Phase 5 keys on), a killed session leaves a pushed head that deliberately undoes its own fix, and nothing restores it until a later cycle happens to notice: precisely the stuck-mid-revert state Phase 1's orphaned-PR handling exists to repair. Skip rung 1 in that case and fall through to rung 2, or to rung 3's hand-off.
   2. **Pre-existing test changed by the fix.** If a test written before the fix asserted the old behavior and the fix's diff changes that test's assertion to the new behavior, that diff is itself a recorded FAIL→PASS — quote the test name and the changed assertion instead of re-running it.
   3. **Neither is available.** Score Tests-fix **FAIL** and do not auto-merge — hand to a human. A bug-fix PR whose regression evidence can't be established by either rung above does not clear the regression gate.
   {{#if SELF_REVIEW_RUBRIC}}

   Repo-specific rubric items:
{{SELF_REVIEW_RUBRIC}}
   {{/if}}

4. **For each FAIL item:**
   - If the fix is mechanical and small, fix it locally, commit, push, and re-score the failed item. Do not re-score items that previously passed.
   - If the item requires judgment (e.g. "is this scope creep?"), leave it as an inline review comment for Phase 6.

5. **Post the self-review as a plain PR comment** — not a formal review API call. The auto-mode classifier blocks `POST /pulls/<n>/reviews` (it misrepresents independent review); a plain comment keeps the audit trail without implying reviewer independence. Compose the body with the `Write` tool to a scratch file and pass it by file — **avoid command substitution** (`--body "$(cat <<'EOF' ... EOF)"`), which some harnesses' command classifiers reject outright:
   \`\`\`bash
   # write the body (below) to a scratch file with the Write tool first, named uniquely per the
   # Phase 3 scratch-file rule, e.g. <repo-root>/.self-review-<branch>.md:
   #   Self-review rubric:
   #   - Scope: PASS — <justification>
   #   - Tests-new: PASS — <justification>
   #   - Tests-fix: PASS — checkout-revert-and-run confirmed FAIL→PASS
   #   - ...
   #
   #   <one-line summary; fold any out-of-diff observations into this body>
   gh-post pr comment <number> -R {{GITHUB_OWNER}}/{{GITHUB_REPO}} --body-file <scratch-file-path>
   # without gh-post: gh pr comment <number> --body-file <scratch-file-path>
   \`\`\`
   Remove the scratch file afterward per the scratch-file-handling rule above.

   Reserve inline line-anchored comments for lines this PR actually adds/changes — an inline comment on a line **outside the diff hunk** is rejected (`HTTP 422: Line could not be resolved`); fold those observations into the comment **body** instead. Do not retry a 422 with a different line number. Omit inline comments entirely if every rubric item passed after fixes and there are no judgment calls to flag.

6. **Cap: one intrinsic-critique pass per PR.** After Phase 6 addresses the rubric's inline comments, do not re-run the rubric internally. Only an external signal — a new reviewer comment or a {{EXTERNAL_SIGNAL_LABEL}} failure — should re-open the iteration loop. Empirical findings (RESEARCH.md §5) show repeated intrinsic critique plateaus by iteration 2 and can regress.

7. Proceed to Phase 5 — address your own comments in Phase 6.

---

### Phase 5 — Wait for review

\`\`\`bash
gh pr view <number> --comments
gh pr view <number> --json reviews
\`\`\`

These show conversation comments and each review's state and summary, but not the text or `path:line` anchor of inline review comments. Where the summary names the findings, Phase 6 can work from it. Where the harness allows it, this read fills the gap: `gh api repos/{{GITHUB_OWNER}}/{{GITHUB_REPO}}/pulls/<number>/comments --jq '.[] | "\(.path):\(.line) — \(.body)"'`. A command allow-list or attribution hook can refuse it even though it only reads. **A refusal, or an empty `--comments` result, is never evidence that no review comments exist** — check `--json reviews` for a submitted review before concluding there is nothing to address. If a review reports findings that can be read in neither its summary nor the inline comments, do not merge: leave the PR open and hand off, naming the review whose findings could not be read.

If no review yet, use `ScheduleWakeup` (delay 270 s) to check again.
After 5 wakeups (~22 min) with no review, proceed anyway.

**Autonomous multi-cycle batch mode** (`/<loop> until you run out of issues` / `do N cycles`): there is no human reviewer between back-to-back cycles, so the ~22 min poll is pure latency. Treat the self-review rubric + green {{EXTERNAL_SIGNAL_LABEL}} as the merge gate and **skip (or cap at one short poll)** this Phase-5 wait — except for do-not-auto-merge / charter-gated PRs, which still hand off for human approval. **Stop condition:** end the batch when the only remaining issues are blocked, charter-gated, or too large for a polish-sized PR, or when a cycle yields no appropriately-scoped work.

---

### Phase 6 — Address comments

**External vs. internal signals.** Comments from a real reviewer and {{EXTERNAL_SIGNAL_LABEL}} failures are *external* signals — keep iterating on them until each is resolved. The self-review rubric posted in Phase 4 is *internal* — once its comments are addressed here, do not re-run the rubric. Per RESEARCH.md §1 and §5, repeated intrinsic critique without an external signal is neutral-to-harmful.

For each comment:
1. Read the comment. Read the referenced source before changing anything.
2. If correct, fix the code.
3. If it conflicts with CLAUDE.md, the issue spec, or a project config file,
   reply with the evidence and do not apply the change.

Compose the commit message with the `Write` tool to a scratch file so the trailer lands on its own line, then commit with `-F` — **avoid command substitution** (`git commit -m "$(cat <<'EOF' ... EOF)"`), which some harnesses' command classifiers reject outright. Stage by name (never `git add -A`). **Do not hardcode the co-author model name** — defer to the harness's standing git rule, which appends the *actual running model* (a hardcoded name misattributes the commit when a different model version is running):
\`\`\`bash
git add <files>
# write the commit message (fix description + blank line + Co-Authored-By trailer) to a scratch file via the Write tool first
git commit -F <scratch-file-path>
git push
\`\`\`
Remove the scratch file afterward per the scratch-file-handling rule in Phase 3.

{{REVALIDATE_INSTRUCTION}} after every fix. Do not push a broken build.

---

### Phase 7 — Documentation accuracy check

This phase is **PR-scoped**: it verifies the docs against *this PR's* implementation. The proactive, repo-wide version (drift unrelated to the current change) is a selectable cycle work-mode — Stage A in Phase 2.

The full table pass was already performed at Phase 4, to ground the **Docs** rubric item. **This phase is a re-check, not a repeat**: go back over the table only to the extent that Phases 5–6 changed the implementation. If no review comment altered anything, confirm that and proceed. This is not the intrinsic-critique re-run Phase 4 step 6 caps — the cap covers re-scoring the rubric, whereas a review comment that changed the implementation is an external signal, and re-checking the docs against it is required.

**Read the implementation first**, then check each doc against it.

{{DOC_CHECK_TABLE}}

If any inaccuracy is found: fix it, commit, and restart this phase from the top.
Only proceed when a complete pass finds nothing wrong.

**Record that the pass ran.** A clean sweep that leaves no trace is indistinguishable from a skipped one. Where Phases 5–6 changed nothing, the Phase 4 self-review comment already carries the record and no further note is needed — say so in the cycle summary. Where anything was re-checked or corrected here, post a short follow-up PR comment naming the rows re-checked and the commit that fixed any of them.

---

### Phase 8 — Merge

**Regression gate.** For each issue in `Closes #N` that is a bug fix or describes incorrect behavior, verify the diff includes a new or modified test (or, for projects whose external anchor is manual validation, a new validation step) that exercises the fix — and that it was confirmed empirically (the Phase 4 revert-and-run, or its fallback ladder when the local anchor cannot run: FAIL/RED with the fix reverted, PASS/GREEN with it restored), not by reasoning alone. If absent, do not merge — either add the regression coverage or reclassify the issue. Per RESEARCH.md §3, regression evidence is the only way to distinguish a real fix from a coincidental patch.

**Do-not-auto-merge path check.** Before invoking `pr-land` (or `gh pr merge`), list the files this PR modifies and check them against the do-not-auto-merge list. If any modified path matches, do not merge automatically — leave the PR open and report to the user for manual review.

\`\`\`bash
git diff --name-only origin/{{DEFAULT_BRANCH}}...HEAD
\`\`\`

Universal entries (any repo):
- `.github/workflows/*` — CI config changes affect downstream review/automation gates
- Any path under a `security/` directory
- A single file with more than 50 lines deleted (check with `git diff --stat origin/{{DEFAULT_BRANCH}}...HEAD`)
{{#if DO_NOT_AUTO_MERGE}}

Repo-specific entries:
{{DO_NOT_AUTO_MERGE}}
{{/if}}

**A path match outranks any merge authorization granted before the diff existed.** A run-level pre-authorization (a dispatch-time flag such as `--allow-merge`, a merge allow-list, a standing "you may merge" instruction) is a property of the *run*; a protected-path match is a property of the *change*, evaluated after any grant. The grant can widen how much merges without review, but it cannot clear a path match, because nobody granting it could see which protected path the diff would touch. When the two disagree, the path match wins: leave the PR open, post a comment naming the matched path and why it is protected, and hand the decision back. Only an authorization given with sight of the matched path clears the hold (the codeowner exception below).

If no modified path matches, proceed:

\`\`\`bash
pr-land {{GITHUB_OWNER}}/{{GITHUB_REPO}} <number> --branch {{BRANCH_PREFIX}}/<short-description> --sha <head SHA the anchor passed on> --method squash --delete-branch
# without pr-land: gh pr merge <number> --squash --delete-branch --match-head-commit <head SHA the anchor passed on>
git checkout {{DEFAULT_BRANCH}} && git pull
\`\`\`

`pr-land` refuses (exit 1) when the PR's head branch is not this cycle's branch, its head is not the SHA the anchor passed on, or any check is not pass/skipping; treat a refusal as a red anchor (re-run Phase 4 step 1 on the new head), never as something to work around. It checks mechanics only: the regression gate, the do-not-auto-merge check and the merge-authority rules in this phase still decide whether to run it at all.

**Review-ready hand-off is a valid terminal state — not a failed cycle.** On a repo with no autonomous merge path (branch-protected `{{DEFAULT_BRANCH}}` requiring an approving review, and/or repository auto-merge disabled), a clean, anchor-green PR's true terminal state is *open + self-review posted + awaiting human approval*. Expect `gh pr merge` → `the base branch policy prohibits the merge` and `--auto` → `Auto merge is not allowed for this repository`. **Never use `--admin`** to bypass a deliberately-configured human gate, and a later self-audit must not score "could not auto-merge" as a failure. A do-not-auto-merge path match blocks **autonomous** merge only: if the human codeowner explicitly authorizes the merge after being shown which protected path matched, that authorization satisfies the hold — proceed (still run the Phase 7 docs sweep + the regression gate above first), and state in the merge report which protected path was overridden and by whose authorization.

**Standing merge authorization does not satisfy the anchor gate.** A run-level merge pre-authorization granted before this PR existed (e.g. a headless dispatch launched with a blanket "may merge" flag) conveys *permission*, not *validation* — where Phase 4 has marked the PR UNVERIFIED because the anchor could not run on anchor-relevant files, the hand-off stands regardless of merge authority. The codeowner exception above is retrospective by construction: it applies only to authorization given *after* the specific protected path has been surfaced to the codeowner, so a flag passed before the PR was written does not satisfy it. The terminal state in that case is open + self-review posted + awaiting a human, which the paragraph above already declares valid rather than failed.

**A structurally-red anchor is a named blocking condition, not an ordinary hand-off.** Where Phase 1 recorded a required workflow that has never succeeded on `{{DEFAULT_BRANCH}}`, the merge gate cannot be satisfied by any change this loop could write, so the hand-off must say that rather than reporting "awaiting review" — the two have entirely different remedies. State which jobs were assessed as carrying no signal for this diff and on what grounds, which jobs carried signal and were green, and the issue tracking the structural failure (file one on the project repo if none exists, and link it). The point is that the owner sees the single action that would unblock every future cycle, instead of a hand-off that reads like a queue.

**Worktree note:** under a `git worktree` workflow (main checkout kept on `{{DEFAULT_BRANCH}}`), `gh pr merge --delete-branch`'s *local* branch deletion can fail with `fatal: '{{DEFAULT_BRANCH}}' is already checked out` — the merge and remote-branch deletion still succeed. Verify the real state with `gh pr view <number> --json state` and delete the remote branch separately rather than treating the local error as a failed merge.

Verify issues auto-closed. Close any that did not:
\`\`\`bash
gh issue list --state open
gh-post issue comment <number> -R {{GITHUB_OWNER}}/{{GITHUB_REPO}} --body "Resolved in PR #<n>."
gh issue close <number>
\`\`\`

**Proceed to Phase 9.** Do not stop here — the self-audit is mandatory whether or not anything was implemented.

**Cycle summary (re-read at the start of Phase 9).** After merging, write a compressed cycle summary:
- **Issues closed:** `#N`, `#M`
- **PR(s) merged:** `#X`
- **Surprises:** anything that didn't go as expected (anchor for the self-audit's reflection prompts)
- **Followups filed:** any new issues filed mid-cycle and where

---

### Phase 9 — Self-audit

1. **Check for duplicates** before filing:
   \`\`\`bash
   gh issue list --repo {{SKILL_REPO_OWNER}}/<slug>-dev-loop --state open
   \`\`\`

2. **Run the self-audit rubric.** For each item, mark PASS / FAIL / "no signal this cycle" with a one-line justification grounded in the cycle's actual events:
   - **Identity drift:** did this cycle act in accordance with the identity stated at the top of this skill?
   - **Instruction clarity:** did any step require interpretation or produce a wrong first attempt?
   - **Edge case coverage:** did any failure mode arise that the Edge cases section does not cover?
   - **Phase friction:** did any phase require significantly more or fewer steps than expected?
   - **Drift candidates:** did any decision feel like it should be encoded in `create-dev-loop.md` rather than re-discovered each cycle?
   - **External-signal quality:** did `{{EXTERNAL_SIGNAL_LABEL}}` actually catch the kinds of issues it's supposed to catch this cycle?

   Per RESEARCH.md §1 and §5, structured rubrics outperform free-form prompts for LLM critique — the same logic that grounds the Phase 4 self-review applies to this retrospective.

3. **For each FAIL item not already tracked, file a labeled issue** so triage knows where the gap belongs:
   \`\`\`bash
   gh-post issue create --repo {{SKILL_REPO_OWNER}}/<slug>-dev-loop \
     --title "<short description of the gap>" \
     --body "<what was ambiguous or missing, and suggested instruction text>" \
     --label <one-of: template-rule | repo-specific | edge-case | research-gap | process>
   \`\`\`

   Label taxonomy:
   - `template-rule` — should be promoted into `create-dev-loop.md`
   - `repo-specific` — belongs only in this skill
   - `edge-case` — should be added to Edge cases
   - `research-gap` — new finding worth a RESEARCH.md entry
   - `process` — meta-issue about how the loop runs

4. **Do not implement or merge changes to the skill itself** — file issues only so a human reviews and approves skill edits.

5. If nothing notable is found, note that explicitly and proceed.

---

### Phase 10 — Next cycle

Return to Phase 1.

---

## Edge cases

**Tests fail during implementation:** diagnose; never skip or use `--no-verify`.
**Tests fail after addressing a comment:** same rule.
**{{EXTERNAL_SIGNAL_LABEL}} fails on the PR (Phase 4 or later):** treat the failing anchor as the highest-priority external signal — fix the underlying cause locally, push, and re-confirm before continuing the rubric or addressing other comments. Do not start or re-run the self-review rubric while {{EXTERNAL_SIGNAL_LABEL}} is failing.
**The external anchor cannot run (tool/interpreter absent or broken in the sandbox, or the sandbox restricts filesystem/tool access to only the target repo's own working directory — common in gardener-dispatched sessions, and possibly extending to blocking creation of a *new* directory inside that allowed root, which rules out cloning a fixture locally as a workaround):** do not claim it green and do not iterate on the sandbox. Flag **UNVERIFIED** and gate on scope (Phase 4): anchor-relevant files changed → mark UNVERIFIED + do-not-auto-merge + hand to CI/human (prefer the CI check on the exact head SHA); no anchor-relevant files (docs-only) → record UNVERIFIED-not-applicable and continue, stating it in the PR body.
**{{EXTERNAL_SIGNAL_LABEL}} has never been green on `{{DEFAULT_BRANCH}}` (structurally red — e.g. a required job fails on absent credentials or an unset secret):** this is not the same as red-on-this-branch, and no change the loop can write will satisfy the gate. Record it at triage (Phase 1), assess per-job signal in Phase 4 so a job carrying no signal for the diff is neither counted as blocking nor mistaken for verification, and hand off in Phase 8 naming the blocking condition and the issue tracking it rather than reporting an ordinary "awaiting review".
**An issue requires a harness-blocked operation (editing `CLAUDE.md`/agent-loaded config, registering an external submodule):** recognize it at triage (Phase 1) — surface to the user for explicit authorization rather than attempting it mid-cycle; never remove a path while `CLAUDE.md` still references it.
**Autonomous multi-cycle batch (`/<loop> until …`):** skip/cap the Phase-5 human-review wait (rubric + green anchor is the gate); still hand off do-not-auto-merge/charter PRs. Stop when only blocked, charter-gated, or too-large work remains, or a cycle yields no scoped work.
**A protected path matches while a blanket merge pre-authorization is in force:** the pre-authorization does not clear the hold — it was granted before the diff existed (Phase 8). Leave the PR open, name the matched path in a comment, and hand the decision back.
**A concurrent session holds the tree or an open PR:** adopt its PR (bring current with `{{DEFAULT_BRANCH}}`, re-run the anchor, review, merge if green) rather than doing nothing; work in a `git worktree` to avoid colliding, and treat a harmless local `--delete-branch` failure as success once `gh pr view --json state` confirms the merge. **Put the worktree inside the repository checkout** (e.g. `.worktrees/<branch>`, added to `.git/info/exclude` so an untracked directory doesn't pollute `git status`), never in `/tmp` or anywhere else outside it: a path-restricted sandbox refuses every read and edit outside the checkout, so a worktree placed there locks the session out of its own working tree one file operation at a time. **In a headless dispatch (e.g. `gardener tend`), do not create a worktree at all** — the run already owns a clone dedicated to it, so there is no concurrent session to collide with, and the checkout can be used directly. The harness scratchpad is a third resource sibling loops contend for, alongside the shared tree and the shared `origin/{{DEFAULT_BRANCH}}`, and unlike those two it fails silently: a scratch file named generically is overwritten by the other loop with no error, so name scratch files uniquely per repo and per cycle (Phase 3) and re-verify anything published from one.
**A test fails intermittently (suspected flake):** re-run the test command once. If the same test fails again, treat it as a real failure and investigate. If it passes on the second run, note the flake in the PR body and proceed — do not suppress or `@Ignore` a test without understanding why it is flaky.
**A review comment is a false positive:** reply with evidence, do not apply the change.
**A `gh` command fails with a transient network/transport error (`http2: client conn could not be established`, `unexpected EOF`):** retry once or twice before treating it as blocked — do not treat the first failure as terminal and silently drop a self-review, commit, or comment.
**Restricted fetch refspec — `gh pr create` fails with "you must first push the current branch to a remote" despite a successful `git push -u`, or `git checkout <branch>` fails with `error: pathspec '<branch>' did not match any file(s) known to git` for a branch that exists on the remote:** the clone's fetch refspec may be restricted to the default branch only (common in gardener-managed or otherwise restricted dedicated checkouts) — confirm with `git config --get-all remote.origin.fetch`. A restricted refspec means `git fetch` never populates a remote-tracking ref for feature branches, and it has two symptoms. *Outbound (a branch this clone just pushed):* `gh pr create`'s and `git branch --set-upstream-to`'s auto-detection both fail even though the push and upstream config succeeded. Pass `--head <branch>` explicitly to `gh pr create` to bypass the remote-tracking-ref lookup rather than retrying the push. *Inbound (an existing remote branch, e.g. a carried-over PR's branch in Phase 1):* `git fetch origin <branch>` succeeds but writes only `FETCH_HEAD`, so the checkout error reads as "the branch does not exist" — it does exist; only the mapping into a local ref is missing. Do not re-fetch the same way or start fresh work. From the default branch, run `git fetch origin +<branch>:<branch>`, which creates the local branch directly, then check it out. The `+` matters because such clones are often reused across runs and can keep a **stale local branch of the same name** — in that case a plain `git checkout <branch>` succeeds silently onto the old commit, so compare `git rev-parse <branch>` against `gh pr view <number> --json headRefOid` before trusting it. The forced update discards local-only commits on that branch, so **only when a local `<branch>` already exists** (`git rev-parse --verify --quiet <branch>` prints a SHA), first run `git fetch origin <branch>` and confirm `git log FETCH_HEAD..<branch>` prints nothing (no unpushed work); with no local branch there is nothing to lose, and that `git log` would itself fail with `unknown revision`, so skip straight to the forced fetch.
{{#if REVIEWER}}**Reviewer addition fails:** proceed to the self-review step in Phase 4. Do not skip to Phase 5 without posting self-review comments — Phase 6 addresses those comments like any other review. If the failure is `Could not resolve user with login 'copilot'`, the skill names the reviewer as `Copilot`; `@copilot` is the form that works. When no reviewer was successfully requested, do not run the Phase 5 poll: no review can arrive, so check `gh pr view <number> --json reviews` once and continue.{{/if}}
**Branch is behind main or has a merge conflict at Phase 8:** rebase onto main, re-run the **same verification set Phase 3 runs** — not just the test command — and force-push before retrying the merge:
\`\`\`bash
git fetch origin
git rebase origin/{{DEFAULT_BRANCH}}
{{COMPILE_CMD}}
{{TEST_CMD}}
{{#if LINT_CMD}}{{LINT_CMD}}{{/if}}
git ls-remote origin refs/heads/<branch>   # full 40-char SHA for the lease below
git push origin <branch>:<branch> --force-with-lease=<branch>:<full-40-char-sha>
\`\`\`
**Verify with everything the required checks run, not a subset.** A force-push commits to the result, so a repository whose required checks also run a formatter, linter or static analysis will otherwise go red on a task the test command never covered, minutes later, from CI. Where the repository's required checks exceed the Phase 3 verification set, run those too rather than trusting the subset.

**`(stale info)` has three unrelated causes; only one justifies backing off.** A bare `--force-with-lease` compares against a maintained remote-tracking ref, which a restricted clone does not have (fetch refspec covering `{{DEFAULT_BRANCH}}` only — see the `gh pr create` entry above); the push is rejected as `! [rejected] <branch> -> <branch> (stale info)`. The explicit `--force-with-lease=<branch>:<sha>` form fixes that, but the expected value is compared against the remote ref literally and abbreviations are never expanded — so a short SHA copied from `git log --oneline` is rejected with the *same* message. A restricted fetch refspec, an abbreviated SHA, and a genuine concurrent push therefore all read identically. Do not treat `(stale info)` as "another session pushed" until the expected SHA has been confirmed **full 40-character** and re-read from the remote at push time (`git ls-remote`; `git rev-parse origin/<branch>` also yields the full form but only reflects the last fetch, so it is the weaker source where the lease is meant to be meaningful). Never fall back to a plain `--force`, which clobbers unseen work in exactly the one case that warranted stopping.

If the rebase produces conflicts that cannot be resolved automatically, close the PR and delete the branch, then return to Phase 1:
\`\`\`bash
gh pr close <number> --comment "Closing: unresolvable merge conflict after rebase."
git checkout {{DEFAULT_BRANCH}}
git push origin --delete {{BRANCH_PREFIX}}/<name>
\`\`\`
**Two issues conflict mid-implementation:** finish the further-along one; file a note on the other.
**Cycle exceeds abort budget:** if the cycle's tool calls exceed ~500 or accumulated context exceeds ~200k tokens without converging, abort rather than push through. The half-life model (RESEARCH.md §4) predicts persistence past a budget is strictly worse than restart with fresh context. Steps:
1. Mark the in-flight PR `Draft` (`gh pr ready --undo <number>`) or, if no PR is open, push the branch with a `WIP:` commit so work isn't lost.
2. File a gap issue on `{{SKILL_REPO_OWNER}}/<slug>-dev-loop` with title `Abort budget exceeded on <branch>` and body containing:
   - **Issues in scope:** the `#N`s the cycle was trying to close
   - **Files modified so far:** path list
   - **Where convergence stalled:** the last phase reached and what was blocking it
   - **Suggested next attempt:** what to try differently on the next run
3. Exit. Do not return to Phase 1 in the same context — restart in a fresh session.
**No issues and no improvements found:** report what was checked; end the loop.
```

---

### 4 — Fill in the placeholders

Use findings from Step 2 to substitute each `{{placeholder}}`. The table below covers both direct substitutions (`{{VAR}}`) and conditional flags (`{{#if VAR}}…{{/if}}`) — every `{{…}}` token in the template, whether a value or a condition, needs a row.

| Placeholder | How to determine it |
|-------------|---------------------|
| `PROJECT_NAME` | Directory name or `name` field in build file |
| `IDENTITY` | One sentence completing "the kind of skill that ___". Draft it from the repo's actual posture: read `CLAUDE.md`, `CONTRIBUTING.md`, and 2-3 recent PRs to infer what *this* skill is optimizing for in *this* repo. The identity must **name what the skill actively rejects** (e.g. "never lets the four sources of truth drift"), not just what it pursues. |
| `REPO_ROOT` | Output of `git rev-parse --show-toplevel`. Used as the *configured* fallback path in the Phase 1 resolution block, not as a hardcoded `cd` target. |
| `REPO_ENV_VAR` | Name of the per-repo override env var the Phase 1 resolver checks first, derived from the repo slug: uppercase, non-alphanumerics→`_`, suffix `_DIR` (e.g. `dpm` → `DPM_DIR`, `medieval-factions` → `MEDIEVAL_FACTIONS_DIR`). Substituted bare (no braces) into `${VAR}` in the resolver. |
| `GITHUB_OWNER/REPO` | `gh repo view --json nameWithOwner -q .nameWithOwner` |
| `SKILL_REPO_OWNER` | `gh api user -q .login` — the authenticated GitHub account that ran `/create-dev-loop`, i.e. the owner of the skill-tracker repo created in Step 6. Not necessarily the same as `GITHUB_OWNER` when the target project lives under an org. If `~/local-skills/<slug>-dev-loop` is already its own git repo with an `origin`, use that remote's owner instead, so a transferred skill repo is not pointed back at its old owner. |
| `DEFAULT_BRANCH` | `gh repo view --json defaultBranchRef -q .defaultBranchRef.name` |
| `BRANCH_PREFIX` | From CONTRIBUTING.md, or `feature` if not specified |
| `COMPILE_CMD` | Fastest command that catches syntax/import errors without running tests. For Maven: `MVN=$([ -f ./mvnw ] && echo ./mvnw \|\| echo mvn) && $MVN compile`. **If the repo has no build system** (docs-only, config-only, single-template repos), substitute the cheapest mechanical consistency check that would actually catch breakage — e.g. a `grep` for unresolved placeholders, `jq -e . <config>`, a YAML/schema lint. If no such check exists, substitute a shell comment naming what gates correctness instead (e.g. `# no build system — see the validation steps below`) so the fence stays valid bash. Substitute the same text everywhere `{{COMPILE_CMD}}` appears (Phase 3 verify block, Phase 8 rebase fence). |
| `TEST_CMD` | Full test suite command from CI workflow or README. For Maven: `$MVN test` (reuse the `MVN` variable set above). **If the repo has no automated test suite** — confirm it (`CLAUDE.md` says so, no test directory, no CI test job); don't assume — substitute a shell comment pointing at the project's manual validation steps, e.g. `# re-run the Phase 3 manual validation checklist`, naming the same check `EXTERNAL_SIGNAL_CMD` renders. Substitute the same text everywhere `{{TEST_CMD}}` appears (Phase 3 verify block, Phase 3 "Confirm the anchor actually executed tests" rule, Phase 8 rebase fence). |
| `LINT_CMD` | Linter/formatter command if present in CI; omit section if absent. Include or omit it consistently everywhere `{{LINT_CMD}}` appears (Phase 3 verify block, Phase 8 rebase fence), so the post-rebase verification covers the same tasks the required checks do |
| `VALIDATION_NOTE` | Only when `COMPILE_CMD` or `TEST_CMD` is a shell comment rather than a real command: a one-line parenthetical placed directly under the Phase 3 verify fence, stating what actually gates correctness — e.g. `(no automated test command or linter exists for this repo — the manual validation checklist in Phase 4 is the real gate)`. Omit the conditional block entirely when both are real commands. |
| `REVALIDATE_INSTRUCTION` | Imperative clause opening the Phase 6 re-verification sentence (capitalized, no trailing period; it is followed by "after every fix"). With a test suite: `Run \`$MVN test\``. Without one: `Re-run the Phase 3 manual validation checklist`. Must name the same check as `TEST_CMD` and `EXTERNAL_SIGNAL_CMD`. |
| `EXTERNAL_SIGNAL_LABEL` | Short label for the anchor used in Phase 4 self-review. `CI` when the repo has CI workflows; `manual validation` when the project uses a fixture or test-command checklist (e.g. a doc-only repo); otherwise a project-specific phrase like `snapshot regression suite`. |
| `EXTERNAL_SIGNAL_CMD` | The command or step list that produces the anchor signal, rendered as a fenced code block indented 3 spaces so it nests under the Phase 4 step 1 list item. For CI: a bash fence containing `pr-wait <owner>/<repo> <number>` (the real owner/repo substituted) with the fallback comment `# without pr-wait: gh pr checks <number> --watch`, followed by one line: exit 0 is green; exit 2 (`BILLING`) means run the `localci` command it prints and then re-run `pr-wait`; any other non-zero exit is red. Record the head SHA the verdict was read on (`gh pr view <number> --json headRefOid -q .headRefOid`) — Phase 8 passes it to `pr-land --sha`. For manual validation: a numbered checklist of validation steps wrapped in a fence (or written as a plain indented checklist). Whichever form is used, the entire substituted block must keep the 3-space indent on every line. |
| `REVIEWER` | Primary human reviewer from CODEOWNERS or recent PRs, or unset. **Never Copilot** (`@copilot` / `Copilot` / `copilot-pull-request-reviewer`): Copilot review spends the GitHub Actions minutes CI needs, so it is off fleet-wide (owner decision 2026-11-18). If the only past reviewer was Copilot, leave `REVIEWER` unset and the loop goes straight to self-review. |
| `SCAN_CHECKLIST` | Repo-specific anti-patterns found in CLAUDE.md + common ones for the language |
| `CODE_PATTERNS` | Bullet list from CLAUDE.md; omit section if no CLAUDE.md |
| `TEST_GUIDANCE` | Framework name, naming convention, file location, any fake/mock patterns |
| `DOC_CHECK_TABLE` | One row per documentation source of truth identified in Step 2 |
| `CLAUDE_MD` | True if `CLAUDE.md` exists in the repo root (`ls CLAUDE.md 2>/dev/null`); controls whether the "Project guidance" line appears in the skill header |
| `SELF_REVIEW_RUBRIC` | Repo-specific objective yes/no rubric items for the Phase 4 self-review. Each item must be answerable from the diff or a command output, not from judgment. Add items only when the repo has anti-patterns or invariants not already covered by the universal items in Phase 4. Examples: "Every `@Override` matches a real superclass method" (Java); "No `console.log` in committed code" (JS); "Every new permission appears in `plugin.yml`" (Bukkit plugin). Format as one indented Markdown bullet per item: `   - **<short-name>:** <objective condition>`. Omit the conditional block entirely if no repo-specific items apply. |
| `DO_NOT_AUTO_MERGE` | Repo-specific paths that require human review before merge (in addition to the universal entries in Phase 8). Common entries: `plugin.yml` (Bukkit plugins), `pom.xml` (Maven projects), `Cargo.toml` (Rust), `package.json` (Node), the project's main config or schema file. Format as one Markdown bullet per entry, with backticks around the path or glob and a brief rationale after an em-dash. Omit the conditional block entirely if no repo-specific entries apply. |
| `TEMPLATE_VERSION` | Short commit SHA of the `create-dev-loop` repo at generation time. Capture with `git -C <path-to-create-dev-loop> rev-parse --short HEAD`. Becomes part of an HTML comment directly below the H1 heading of the generated skill so future cycles can detect template drift. |
| `GENERATED_AT` | ISO-8601 UTC timestamp at generation time. Capture with `date -u +%Y-%m-%dT%H:%M:%SZ`. Pairs with `TEMPLATE_VERSION` in the HTML-comment header. |

**When the repo has no build system or no automated test suite**, `COMPILE_CMD`, `TEST_CMD`, `REVALIDATE_INSTRUCTION`, `VALIDATION_NOTE`, and `EXTERNAL_SIGNAL_CMD` must all name the *same* check — whatever the project actually gates correctness on. Also reword the Phase 3 "Confirm the anchor actually executed tests" rule and the Edge cases entries that name tests — "Tests fail during implementation", "Tests fail after addressing a comment", "A test fails intermittently", and the post-rebase verification step of "Branch is behind main or has a merge conflict at Phase 8" — so they refer to that check rather than a test suite (an "executed-test count from `# re-run the manual checklist`" is not a sentence a generated skill should carry); keep the entry order, wording of the surrounding rules, and phase numbers unchanged.

For `SCAN_CHECKLIST`, always include these universal items plus any repo-specific ones:
- Missing tests on new public methods
- Doc drift between sources of truth
- Unhelpful error messages or missing usage strings on commands

For `DOC_CHECK_TABLE`, include only sources that actually exist in the repo. Example row format:
```
| `path/to/file` | What to verify against the implementation |
```

---

### 5 — Register the skill

```bash
mkdir -p ~/local-skills/<slug>-dev-loop
# (file already written in step 3)
ln -sf ~/local-skills/<slug>-dev-loop/<slug>-dev-loop.md \
        ~/.claude/commands/<slug>-dev-loop.md
```

Confirm:
```bash
ls -la ~/.claude/commands/<slug>-dev-loop.md
```

Report the skill name (`/<slug>-dev-loop`) and a one-paragraph summary of the key
repo-specific choices made (build system, test command, doc sources, reviewer, branch prefix).

---

### 6 — Create a private GitHub repo for the skill

**Skip this step if `MODE=update`** — the repo already exists from the initial generation. (Run only when `MODE=fresh` or `MODE=overwrite`.)

Every command in this step is safe to re-run: under `MODE=overwrite` the repo, remote, and labels already exist, so each is re-asserted rather than created a second time.

Initialize the local skill directory as a git repo and find out which repo it belongs to:

```bash
cd ~/local-skills/<slug>-dev-loop
git init
git branch -m main
git remote get-url origin 2>/dev/null
```

Set `<skill-repo>` to the `owner/name` part of that URL, or to `<login>/<slug>-dev-loop` (with `<login>` from `gh api user -q .login`) if it printed nothing. An existing `origin` is left as it is, so a skill repo that has since been transferred or renamed keeps its working remote, and every later use of the repo in this step and Step 7 follows it through `<skill-repo>`.

Check the repo's visibility:

```bash
gh repo view <skill-repo> --json isPrivate -q .isPrivate 2>/dev/null
```

- **`true`:** the repo exists and is private. Continue.
- **`false`:** the repo is public. Stop and report it — a generated skill records repo internals and must not be published. Do not push, and do not change the repo's visibility.
- **No output:** the repo was not found, so create it. If `gh repo view` failed for another reason and the repo does exist, this command fails rather than touching it:

  ```bash
  gh repo create <skill-repo> --private --description "Autonomous dev loop skill for {{PROJECT_NAME}}"
  ```

Commit the skill file and push. Use the commit message `Initial commit: <slug>-dev-loop skill` when `MODE=fresh` and `Regenerate <slug>-dev-loop skill` when `MODE=overwrite`. The `generated-at` comment differs on every run, so it is ignored when deciding whether anything changed: if nothing else did, the committed file is restored and no commit is made.

```bash
cd ~/local-skills/<slug>-dev-loop
git remote get-url origin >/dev/null 2>&1 || \
  git remote add origin https://github.com/<skill-repo>.git
if git rev-parse -q --verify HEAD >/dev/null && \
   [ "$(git show HEAD:<slug>-dev-loop.md | grep -v '^<!-- generated-at: ')" = \
     "$(grep -v '^<!-- generated-at: ' <slug>-dev-loop.md)" ]; then
  git checkout HEAD -- <slug>-dev-loop.md
else
  git add <slug>-dev-loop.md
  git commit -m "<commit message for this MODE>"
fi
git push -u origin main
```

If the push is rejected, stop and report it — the remote has history this directory does not. Never force-push over it.

The GitHub repo serves as the issue tracker for self-audit findings. When the generated skill's Phase 9 says "file issues there for human review", issues go here.

Create the gap-issue labels used by Phase 9 so they exist when the first cycle runs:

```bash
for entry in \
  "template-rule:FFD700:Should be promoted into create-dev-loop.md" \
  "repo-specific:0E8A16:Belongs only in this skill" \
  "edge-case:FBCA04:Should be added to Edge cases" \
  "research-gap:B60205:New finding worth a RESEARCH.md entry" \
  "process:CFD3D7:Meta-issue about how the loop runs"; do
  IFS=: read -r name color desc <<< "$entry"
  gh label create "$name" --force --color "$color" --description "$desc" --repo <skill-repo>
done
```

---

### 7 — Record the skill in a personal catalog (optional)

**Skip this step if `MODE=update`** — the entry already exists from the initial generation, if one was made. (Run only when `MODE=fresh` or `MODE=overwrite`.)

Some users keep a personal catalog repo listing every skill they have and where it lives. This is entirely opt-in: it is configured by pointing `$CLAUDE_SKILLS_CATALOG` at that repo's working directory, and there is no default path — a hardcoded one would mean writing into a directory the user never asked this skill to touch. Check first:

```bash
[ -n "$CLAUDE_SKILLS_CATALOG" ] && [ -d "$CLAUDE_SKILLS_CATALOG/.git" ] && echo present || echo absent
```

**If absent** (unset, or set to something that isn't a git repo), skip this step silently — it is not required for the generated skill to work (Step 5 already registered the slash command). Do not create the directory or repo on the user's behalf, and do not guess at a catalog location.

**If present**, open `$CLAUDE_SKILLS_CATALOG/README.md` and add a row to its skills table using the `<skill-repo>` value from Step 6. If a row for `<slug>-dev-loop` already exists, replace that row in place rather than appending a duplicate. Match the existing table's column order rather than assuming this one:

```
| <slug>-dev-loop | `/<slug>-dev-loop` | [<skill-repo>](https://github.com/<skill-repo>) | Autonomous dev loop for {{PROJECT_NAME}} |
```

Then commit and push, skipping the commit when an existing row already matched:

```bash
cd "$CLAUDE_SKILLS_CATALOG"
git add README.md
git diff --cached --quiet || git commit -m "Add <slug>-dev-loop skill"
git push
```

If the catalog has no README table to append to, skip rather than inventing one.
