# Devflow — Cross-Tool AI Workflow Orchestrator

[![test](https://github.com/yuriykuzin/devflow/actions/workflows/test.yml/badge.svg)](https://github.com/yuriykuzin/devflow/actions/workflows/test.yml)

Automates the planning → implementation → review pipeline across multiple AI coding tools (Claude Code, Codex CLI, opencode, Gemini CLI, Cursor).

## How It Works

Devflow adds a **cross-tool orchestration layer** on top of [Superpowers](https://github.com/obra/superpowers). It delegates internal process to superpowers skills (brainstorming, writing-plans, TDD, code review) and adds **external review loops** by calling other AI tools via their CLI.

```
You (in Claude Code):  "devflow:run — add caching for /skills endpoint"
  │
  ├─ Phase 1: PLAN (current tool + superpowers:brainstorming + superpowers:writing-plans)
  │    └─ External review (read-only): "Review this plan..." → iterate until OK
  │
  ├─ Phase 2: IMPLEMENT (external tool or current tool + superpowers:subagent-driven-development)
  │    └─ External review (read-only): "Review this code..." → iterate until OK
  │
  └─ Phase 3: REVIEW (cross-tool verification)
       └─ Both current tool and external tool review final result
       └─ Report saved to docs/devflow/reports/
```

## Requirements

- At least one external CLI tool: `codex` (recommended) or `claude`
- Bash access (all agentic environments provide this)
- `python3` (used by `scripts/devflow-config.py` to resolve execution-profile config)
- **Optional**: [Superpowers](https://github.com/obra/superpowers) plugin for internal workflow skills (brainstorming, TDD, etc.). Devflow works without it but is more powerful with it.

## Installation

Follows the superpowers pattern: **clone → symlink → done**.

### Quick install

```bash
git clone https://github.com/yuriykuzin/devflow.git ~/.codex/devflow
~/.codex/devflow/install.sh
```

You can clone to **any directory** — the install script creates symlinks pointing to wherever it lives. `~/.codex/devflow` is the recommended convention.

Run `install.sh --status` to check, `install.sh --choose` to select tools, or `install.sh --uninstall` to remove.

### Manual install (per platform)

**Codex CLI** — one directory symlink (Codex scans recursively):
```bash
mkdir -p ~/.agents/skills
ln -s /path/to/devflow/skills ~/.agents/skills/devflow
```

**Claude Code** — registered automatically by `install.sh` (creates local marketplace + copies to plugin cache). Restart Claude Code after install. If skills don't appear, start with:
```bash
claude --plugin-dir /path/to/devflow
```

**opencode** — one symlink **per skill**, because opencode discovers
`~/.config/opencode/skills/<name>/SKILL.md` and a single link to the whole `skills/` tree
would bury every skill one level too deep:
```bash
mkdir -p ~/.config/opencode/skills
for d in /path/to/devflow/skills/*/; do ln -s "${d%/}" ~/.config/opencode/skills/"$(basename "$d")"; done
```

**Cursor** — reads plugin manifest from the repo directly (no setup needed).

**Gemini CLI** — reads `GEMINI.md` and `gemini-extension.json` from the repo directly.

**Config** (optional):
```bash
mkdir -p ~/.devflow
cp /path/to/devflow/config.default.yaml ~/.devflow/config.yaml
```

## Updating

```bash
cd /path/to/devflow && git pull
```

Codex, opencode, Cursor, and Gemini use symlinks or direct reads — changes propagate instantly.
Claude Code uses a cached copy — re-run `install.sh` after pulling to update the cache.

## Uninstalling

```bash
/path/to/devflow/install.sh --uninstall
```

Or manually:
```bash
rm ~/.agents/skills/devflow                                          # Codex
rm -rf ~/.devflow                                                     # Config (optional)
```

## Multi-Agent Coexistence

Devflow works seamlessly across multiple agentic apps on the same machine:

- **Single source of truth**: the git repo — clone it anywhere, symlinks point back
- **Shared config**: `~/.devflow/config.yaml` is read by all agents
- **Symlinks**: Codex (`~/.agents/skills/devflow`) points back to the repo
- **Direct reads**: Cursor and Gemini read from the repo directory; Claude Code uses a plugin-cache copy (re-run `install.sh` after `git pull`)
- **Session files**: stored under `RUN_DIR`, a deterministic path derived from a hash of
  the repo root under `${DEVFLOW_RUN_HOME:-$HOME/.devflow/run}` (namespaced per project, never
  inside the repo, and never under a write-mode call's default writable roots) —
  `bash scripts/devflow-runner.sh dir` always resolves back to the same directory
  for a given checkout; run it to recover the path rather than guessing. Abandoned run dirs
  are auto-reclaimed after `DEVFLOW_RUN_TTL_DAYS` (default 7) days of inactivity. Only dirs
  that are ours (uid match) and past the TTL are pruned, and the age is measured from last use,
  so a steadily-reused checkout is never swept. Concurrency is a convention, not an enforced
  guarantee: one devflow pipeline per checkout at a time, parallel work in git worktrees
- **Per-project overrides**: `.devflow.yaml` in project root overrides global config

## Configuration

Global config: `~/.devflow/config.yaml`
Project override: `.devflow.yaml` in project root

### Which tool reviews

The point of an external review is a **different** tool's eyes, so the reviewing backend is
picked by which tool is hosting the run — not by one global switch:

```yaml
external_review:
  from_claude: codex     # hosted by Claude Code → external review via codex
  from_codex: none       # hosted by Codex → internal personas only
```

`none` means the host runs its internal persona reviewers and the orchestrator decides from
those alone. `backend:` remains the fallback for a host not listed, and still selects the
implementer backend for handoff calls:

```yaml
backend: claude   # or: codex
```

You can also override per-project by creating `.devflow.yaml` in the project root with just:
```yaml
backend: codex   # this project uses Codex regardless of global setting
```

### Full Config Reference

```yaml
backend: claude           # codex | claude — change this one line to switch

claude:
  reviewer:
    model: "opus"          # CLI alias — current Opus model
    effort: "max"          # --effort max (thorough reviews)
  implementer:
    model: "sonnet"        # CLI alias — current Sonnet model
    effort: "high"         # --effort high (fast implementation)
  session_reuse: true

codex:
  command_path: ""         # "" = auto-resolve & validate (exec --json), prefer Homebrew,
                           # skip NVM-shadowed old CLI; set absolute path to force
  reviewer:
    model: "gpt-6.1-terra"
    effort: "high"         # via -c 'model_reasoning_effort="..."'
  implementer:
    model: "gpt-5.5"
    effort: "high"
  session_reuse: true

autonomy: attended         # attended | unattended
output_dir: "docs/devflow/reports"
```

> The only keys that change behavior are `backend`, `model`, `effort`, `command_path`, `session_reuse`, `autonomy`, `output_dir`, `review_personas`, and `integrations`. The CLI invocation (flags, read-only vs write posture, session capture) is built by the runner — see `skills/using-devflow/references/cross-tool-runner.md`.

**Environment overrides** (not config-file keys): `DEVFLOW_RUN_TTL_DAYS` (default `7`) sets how many idle days before an abandoned per-project run dir under `${DEVFLOW_RUN_HOME:-$HOME/.devflow/run}` is auto-reclaimed on the next `dir` call; set it to a non-number to disable the sweep entirely.

### Execution profiles (optional)

`roles` binds devflow's process roles (`implementer`, `reviewer`, `verifier`) to a named host
subagent instead of the default execution path; `review.max_passes` caps how many reviewer
passes a single deliverable may consume. `max_passes` counts individual reviewer **calls**, not
review rounds: on the unbound (default) path, one round dispatches every internal persona plus
(when configured) one external call, so it costs `(personas + external)` passes, not 1 — set
`max_passes` at least that high, or bind `roles.reviewer.agent` to a single named agent so a
round costs exactly one pass. `implement` and `run` share one budget for the same deliverable,
they don't each get their own. Neither key does anything unless it's set:

```yaml
roles:
  implementer: { agent: "" }   # "" = default execution path (host personas/CLI, today's behaviour)
  reviewer:    { agent: "", lens: "" }
  verifier:    { agent: "" }
review:
  max_passes: 0                # 0 = unlimited — the shipped default, unchanged from before this feature
  fallback_to_host: false      # true = an unresolvable named agent falls back to the default path
```

There are two ways to set these bindings:

1. **Inline**, directly under `roles:`/`review:` in `~/.devflow/config.yaml`, as above.
2. **Via `executor_manifest: <path>`** — a path to a file conforming to
   [`docs/contracts/executor-manifest-v1.md`](docs/contracts/executor-manifest-v1.md), an
   agnostic contract that any execution layer can produce (an example producer is
   claude-orchestrator, which writes `~/.claude/orchestrator/executor-manifest.yaml`, but
   devflow does not depend on it or on any other specific one). When
   `executor_manifest` is set and the file exists, its `roles` and `budgets.review_passes` /
   `budgets.fallback_to_host` **override** the inline values above; the inline block remains as a
   fallback for anyone without a manifest installed.

**Trust rule**: `roles.*.agent`, `review.max_passes`, `review.fallback_to_host`, and
`executor_manifest` itself are honoured only from `~/.devflow/config.yaml` and the shipped
defaults — the same rule as `codex.command_path`. A project-level `.devflow.yaml` can never set
any of them; an attempt is dropped with a `WARN ignored untrusted key ...` line, never applied
without a trace. `roles.reviewer.lens` is the one exception — not trust-restricted, since it only names
which lens a pass used for the report.

**Runner CLI** — the pass budget and preflight are driven by `scripts/devflow-runner.sh`:

- `passes init --deliverable <id> --max <n>` — fixes the review-pass budget for the
  deliverable's life (`n` ≥ 0; `0` = unlimited). Idempotent: calling it again with the *same*
  `n` is a no-op; a *different* `n` is refused (the budget doesn't move mid-run — `dir --fresh`
  is the only reset).
- `passes reserve --deliverable <id> --call-id <cid>` — charges one pass before a reviewer call.
  No `--max` flag any more; it reads the budget `init` already fixed and refuses to run if `init`
  was never called (never defaults to unlimited). The same `--call-id` reserved twice is a no-op,
  never a double charge.
- `passes reserve --deliverable <id> --call-id <cid> --confirm --open <n>` — reserves one
  diff-only confirmation round that is allowed *outside* the budget once `max_passes` is spent
  and a fix has not been re-reviewed. `--open <n>` is the number of CONFIRMED + Important findings
  the fix wave addressed. Rounds are not capped at one: each fix wave gets its own, and each is
  recorded in the same ledger with a 4th field `confirm` (`cid, ts, -, confirm, open-before, open-after`),
  which `used` does not count. The runner refuses a round with exit `3` `CONFIRM_STILL_OPEN` while
  another round is open, and with exit `3` `CONFIRM_STALLED` after two consecutive rounds that did
  not reduce the open count (the no-progress rule). While budget remains (or is unlimited) it exits
  `4` `CONFIRM_NOT_NEEDED`, so it can never become a free extra pass. A same-id replay of an open
  round is a no-op (`0`).
- `passes close --deliverable <id> --call-id <cid>` — marks a reserved call closed. A confirm
  round also takes `--open <n>`: the open count after its verdict (this is what the no-progress
  rule reads). `--open` on an ordinary call, or a confirm without it, exits `2`.
- `passes status --deliverable <id>` — always exits `0`; prints
  `used=<u> max=<n|-> open=<call-id,...> done=<yes|no> scope=<digest|->` (`max=-` when `init`
  was never called), plus a trailing ` confirm=<call-id>` once a confirmation pass was reserved.
- `passes complete --deliverable <id> --scope <digest> --verdict <clean|blockers>` — writes the
  deliverable's `.done` record once every reservation on it has been closed.
- `preflight --roles-file <path> --host <host> [--expect-host <h>] [--write-effective <path>]` —
  checks whether every bound agent is actually usable before a phase starts calling it.
  `--write-effective <path>` writes `effective-roles.json` on the exit-`0` path only (see
  "Artifacts" below).
- `scope-digest [--base <sha>]` — prints a stable digest of the current working tree (tracked +
  untracked, dirty included), the same content-addressed snapshot the freshness gate already
  trusts. Skills record it as `result.yaml`'s `scope_digest` and pass it to `passes complete
  --scope`. `--tree-out <file>` also writes a git tree object of the working tree (built from a
  throwaway index; the real index is untouched) — the diff base of a confirmation pass.
- `checks run` and `gate` — see "Pre-review checks and the DONE gate" below.

| Command | Exit | Meaning |
|---|---|---|
| `passes init` | `0` | Budget written, or already set to the same value. |
| `passes init` | `2` | `--max` was not a non-negative integer. |
| `passes init` | `8` | `BUDGET_ALREADY_SET max=<old>` — a *different* budget was already fixed for this deliverable. |
| `passes reserve` | `0` | Reserved, or the same `--call-id` was already reserved (no-op). |
| `passes reserve` | `2` | `BUDGET_NOT_INITIALIZED` — `passes init` was never called for this deliverable. |
| `passes reserve` | `3` | `BUDGET_EXHAUSTED used=<u> max=<n>`. |
| `passes reserve` | `3` | `CONFIRM_STILL_OPEN call-id=<cid>` — another confirmation round is still open. |
| `passes reserve` | `3` | `CONFIRM_STALLED` — two consecutive confirmation rounds did not reduce the open blocking count. Stop as `NEEDS_USER_DECISION`. |
| `passes reserve` | `4` | `CONFIRM_NOT_NEEDED` — `--confirm` while budget remains (or is unlimited). |
| `passes reserve` | `2` | `--confirm` without a digit-only `--open`, or `--open` without `--confirm` (usage). |
| `passes reserve` | `9` | `--call-id` already closed (replay). |
| `passes close` | `0` | Closed. |
| `passes close` | `1` | No reservation found for that deliverable/call-id. |
| `passes complete` | `0` | `.done` record written. |
| `passes complete` | `1` | Open (unclosed) call ids remain for this deliverable. |
| `preflight` | `0` | Nothing bound, or every binding resolved (or `fallback_to_host: true` downgraded a miss to a reported fallback). |
| `preflight` | `4` | `MISSING_AGENT role=agent` — a bound agent does not resolve on this host, and `fallback_to_host` is `false`. |
| `preflight` | `5` | `NO_NAMED_AGENTS host=<h>` — this host doesn't support named-agent delegation at all, and a binding is set anyway, with `fallback_to_host` `false`. |
| `preflight` | `6` | `INVALID_PROFILE <reason>` — the roles-file's profile shape is invalid (bad version, unknown role, non-integer `max_passes`, non-string `agent`, ...); also returned by `devflow-config.py resolve` for an `executor_manifest` pointing at an unsupported version or a missing file (`ERROR executor_manifest version <v> unsupported` / `ERROR executor_manifest not found <path>`). |
| `preflight` | `7` | `HOST_MISMATCH manifest=<a> host=<b>` — the resolved manifest's `host` differs from the host actually running this phase; a manifest built for one host's agent catalogue does not apply to another. |
| `scope-digest` | `0` | Digest printed. |
| `scope-digest` | `1` | Could not snapshot the working tree. |

**Fallback semantics**: an unresolvable named-agent binding is never substituted without a trace. With
`review.fallback_to_host: false` (the default) it's a hard preflight error (exit `4`/`5` above).
With `review.fallback_to_host: true` it's downgraded to a reported fallback — one
`FALLBACK_TO_HOST role=agent` line on `preflight`'s output — and the fallback is applied *through*
`effective-roles.json`: that role's `agent` is written as `""` (the default execution path) and
also listed in `effective-roles.json`'s `fallbacks[]` array, so a skill reading bindings always
sees which roles fell back and why, never a hidden default.

**Artifacts** written under `RUN_DIR` (`bash scripts/devflow-runner.sh dir`):

- `effective-roles.json` — written by `preflight --write-effective <path>`: the resolved
  bindings a skill actually uses —
  `{"implementer":"<agent|''>","reviewer":"<agent|''>","reviewer_lens":"<lens>","verifier":"<agent|''>","fallbacks":[{"role":..,"requested":..}]}`.
- `passes-<deliverable>.max` — the fixed budget, written once by `passes init`.
- `passes-<deliverable>.tsv` — the reservation ledger: one line per call-id, reserved/closed epoch.
- `passes-<deliverable>.done` — the completion record written by `passes complete`
  (`scope=<digest> closed=<n> verdict=<clean|blockers> ts=<epoch>`).
- `checks.txt` — the full log of the last `checks run` (command, output and exit code per check).
- `checks.status` — one line: `status=<pass|fail|none> digest=<d> base=<b|-> source=<config|discovered> ran=<n> failed=<n>`; written last, which is what `gate` reads.
- `<phase>-reviewed.digest` — the scope digest recorded at every reviewer dispatch (`impl-review`, `final-review`); `gate` compares the current tree against it.
- `<phase>-reviewed.gittree` — the git tree object recorded at the same moment (`scope-digest --tree-out`); a confirmation pass diffs against it.
- `result.yaml` — the result contract (see below), written on every terminal path.

**Defaults leave behaviour unchanged** — with nothing configured, inline or via manifest
(`roles.*.agent: ""`, `review.max_passes: 0`, `executor_manifest: ""`), devflow's execution is
identical to before this feature existed — no agent bindings, no pass limit — **except that
`result.yaml` is now always written on every terminal path, and every review round runs the
project's checks first; `DONE` requires them to pass on the last reviewed tree** (see
"Pre-review checks and the DONE gate"; `result.yaml` itself is additive, nothing reads it unless
something chooses to). **To disable a profile**, remove (or blank) the keys you set; there is no
separate "off" flag because absence already means off.

See [`docs/contracts/`](docs/contracts/) for the full schemas — the executor manifest (L1→L2) and
the result contract (L2→L1, `$RUN_DIR/result.yaml`) — both versioned, agnostic contracts that any
execution or process layer may implement.

### Pre-review checks and the DONE gate

Before every review round devflow runs the project's own checks (tests/lint/build), so reviewers
get the results in their brief and a broken build is never reviewed blind. A run can end `DONE`
only when the last review read the current tree **and** the checks passed on that same tree; this
applies on every path, including the default (no profile) one.

Trust: a project `.devflow.yaml` `checks.commands`, and any discovered command, run that
repository's own code on your machine, so run devflow only on repositories you trust.

The `checks.commands` key (in `~/.devflow/config.yaml` or a project `.devflow.yaml`):

```yaml
checks:
  commands: []   # empty = discover from the project; ["true"] = explicit "this project has no checks"
```

An empty list triggers discovery. Every source that matches is used, in this order, with no dedupe:

1. `test/run.sh` → `bash test/run.sh`
2. Makefile `test:` / `lint:` targets → `make test` / `make lint`
3. `package.json` scripts `lint`, `typecheck`, `build`, `test` → `<pnpm|yarn|npm> run <script>`
   (package manager chosen by lockfile; npm's default `no test specified` placeholder is skipped)
4. `Gemfile` + `spec/` → `bundle exec rspec`; `Gemfile` + `.rubocop.yml` → `bundle exec rubocop`
5. `pytest.ini`, or `[tool.pytest` in `pyproject.toml` → `uv run --frozen pytest` if `uv.lock`
   exists, else `poetry run pytest` if `poetry.lock` exists, else `python3 -m pytest`

`$RUN_DIR/checks.txt` records `source=discovered` plus every command it ran. A project with no
checks sets `checks.commands: ["true"]`: an explicit, visible opt-out. A project `.devflow.yaml`
may set this key (it is not trust-restricted; discovery already runs repo code).

A check that changes the tree (an autofixing linter, build output that is not git-ignored) fails the
run, because its own result would describe a tree that no longer exists. `checks.txt` names the
changed paths; the fix is to add the output to `.gitignore` or revert the autofix. devflow's own
`output_dir` is excluded from every snapshot (scope digest, `checks run`, `gate`, `--tree-out`), so
saving a report never changes a digest.

`scripts/devflow-runner.sh checks run [--config <resolved-config.json>] [--base <sha>]` and
`scripts/devflow-runner.sh gate --phase <final-review|impl-review> [--base <sha>] [--fallback-phase <p>]`:

| Command | Exit | Meaning |
|---|---|---|
| `checks run` | `0` | Every check passed (`status=pass`). |
| `checks run` | `1` | At least one check failed, or a check changed the tree (`status=fail`). |
| `checks run` | `2` | Usage error, or `INVALID_CHECKS <reason>` — a malformed `checks.commands` is never silently replaced by discovery. |
| `checks run` | `3` | Nothing configured and nothing discovered (`status=none`). |
| `checks run` | `4` | `SNAPSHOT_FAILED` — the tree could not be snapshotted, or `checks.status` could not be written. |
| `gate` | `0` | `GATE=ok` — the last review read the current tree and the checks passed on it. |
| `gate` | `1` | `GATE=blocked`, with one `REASON=` line per blocker. |
| `gate` | `2` | Usage error. |
| `gate` | `4` | The tree could not be snapshotted (`REASON=snapshot-failed`). |

`gate` prints `REVIEWED=<fresh|stale|missing>`, `CHECKS=<pass|fail|none|stale|missing>`, `GATE=<ok|blocked>`,
then the `REASON=` values:

| `REASON=` | Meaning |
|---|---|
| `no-review-recorded` | No reviewer dispatch recorded a digest for this phase. |
| `unreviewed-changes` | The tree changed after the last review. Needs one more review pass (see the confirmation pass under "Execution profiles"). |
| `checks-failed` | The checks ran on this tree and failed. |
| `checks-not-run` | `checks run` found nothing to run (`status=none`). Set `checks.commands: ["true"]` if that is intended. |
| `checks-stale` | The checks passed, but on another tree or another `--base`. Run them again. |
| `checks-missing` | `checks run` never completed for this run. |
| `snapshot-failed` | The tree could not be read (exit `4`). A tool/environment failure, not a content verdict. |

`--fallback-phase <p>` makes `gate` read `<p>`'s review record only when this phase has none (an
implement round that spent the whole budget means the final review never dispatched).

### Model Tiers

| Role | claude backend | codex backend | Purpose |
|------|---------------|---------------|----------|
| Reviewer | opus / max | gpt-6.1-terra / high | Thorough plan and code reviews |
| Implementer | sonnet / high | gpt-5.5 / high | Fast, capable code generation |
| Orchestrator | (host model) | (host model) | The agent running devflow (e.g., opus-4.6) |

### Session Reuse

When `<backend>.session_reuse: true`, devflow captures the session ID on the first call and resumes subsequent iterations in the same session. This:
- Saves ~20k tokens per resumed call
- Preserves review context across iterations
- Enables session handoff between phases (plan review → implementation review)

Session capture is done by the runner via `scripts/devflow-json.py` (a stdlib-only,
fail-closed JSON extractor — no `jq` dependency), and differs by backend:
- **claude**: `session_id` from the `--output-format json` object, resume with `--resume <id>`
- **codex**: `thread_id` from the `--json` JSONL, resume with `exec resume <id>` using the
  same full flag shape as a fresh call (`-c model_reasoning_effort` before `exec`,
  `--json`, `-m`)

### External Calls Are Non-Blocking

External reviews are launched in the background and polled via their event stream
(adaptive backoff, ~8–10 min hard-cap), so they never die at a host's command timeout.
The codex binary is auto-resolved and validated (`exec --json` support; Homebrew
preferred; NVM-shadowed CLIs skipped) — override with `codex.command_path`. The skill reads
`.devflow.yaml` and passes `backend`/`model`/`effort` as explicit flags on each call; the
runner resolves the trusted binary itself (never from a flag). The
canonical procedure lives in `skills/using-devflow/references/cross-tool-runner.md`.

## Skills

| Skill | Description | When to use |
|-------|-------------|-------------|
| `devflow:plan` | Planning with cross-tool review loop | "Plan this feature" |
| `devflow:implement` | Implementation with cross-tool review | "Implement this plan" |
| `devflow:review` | Cross-tool review of existing code | "Review my changes" |
| `devflow:run` | Full pipeline (plan → implement → review) | "Build this feature end-to-end" |

## Relationship with Superpowers

Devflow and superpowers are **complementary, not competing**:

| Level | What | Who |
|-------|------|-----|
| Cross-tool orchestration | Which tool does which step, external review loops, session management | **devflow** |
| Single-tool process | How to brainstorm, plan, write tests, review code within one agent | **superpowers** |

### Priority rules

- **User says "devflow"** or mentions cross-tool review → devflow orchestrates, superpowers used internally
- **User says "plan this feature"** without mentioning cross-tool → superpowers only
- **Never invoke both** devflow:plan AND superpowers:writing-plans for the same task — devflow already delegates to superpowers

### Without superpowers

Devflow works standalone — cross-tool orchestration, session reuse, and external reviews are fully independent. Internal process quality is lower (no brainstorming skill, no TDD enforcement), but devflow's core value is unaffected.

If superpowers updates (new skills, improved TDD), devflow automatically benefits because it delegates rather than reimplements.

## File Structure

```
devflow/
├── install.sh                      # Installer with --status / --uninstall
├── config.default.yaml             # Default config template
├── README.md                       # This file
├── GEMINI.md                       # Gemini CLI instructions
├── gemini-extension.json           # Gemini extension manifest
├── .claude-plugin/plugin.json      # Claude Code plugin manifest
├── .cursor-plugin/plugin.json      # Cursor plugin manifest
├── .codex/INSTALL.md               # Agent-readable install instructions
├── skills/                         # Skill definitions (shared by all agents)
│   ├── using-devflow/SKILL.md      # Entry point — skill discovery
│   ├── using-devflow/references/   # Platform tool mappings + cross-tool-runner.md (canonical external-call procedure)
│   ├── devflow-plan/SKILL.md       # Plan with cross-tool review
│   ├── devflow-implement/SKILL.md  # Implement with cross-tool review
│   ├── devflow-review/SKILL.md     # Standalone cross-tool review
│   ├── devflow-review/references/  # review-personas.md (persona lenses + tiers)
│   └── devflow-run/SKILL.md        # Full pipeline orchestrator
├── scripts/                        # The one load-bearing sh + its helpers
│   ├── devflow-runner.sh           # Supervises the long backend CLI: dir + run-external
│   └── devflow-json.py             # stdlib-only JSON extractor (verdict/session), fail-closed
└── test/                           # Offline, deterministic harness (see test/README.md)
    ├── run.sh                      # Test runner
    ├── smoke-real-codex.sh         # opt-in real-CLI smoke test (needs token, not in CI)
    ├── cases/                      # One file per case (10-dir, 30-invoke, …)
    └── lib/                        # Fakes (fake-codex, fake-claude) + assert/sandbox helpers
```

After installation:
```
/path/to/devflow/                              # Git repo = single source of truth
~/.devflow/config.yaml                         # Global configuration
~/.agents/skills/devflow                       # Codex: symlink → skills/
~/.claude/plugins/cache/devflow-local/...       # Claude Code: plugin cache
```

## Development

Run the offline test harness — no API token, no network. It drives the real `scripts/devflow-runner.sh` against fake codex/claude stubs in throwaway sandboxes:

```bash
bash test/run.sh            # all cases
bash test/run.sh 30 60      # only cases matching these prefixes
```

CI runs the same suite on Linux and macOS on every push and PR. See [`test/README.md`](test/README.md) for how the harness stays honest and the seams it exposes.

## License

MIT
