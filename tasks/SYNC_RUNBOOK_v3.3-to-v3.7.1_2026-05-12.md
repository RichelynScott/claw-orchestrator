# claw-orchestrator: Sync runbook v3.3.0 -> v3.7.1 (2026-05-12)

**Author:** CLAW_SYNC_ENGINEER (Opus subagent)
**Fork:** `richelynscott/claw-orchestrator`
**Upstream:** `Enderfga/claw-orchestrator`
**Drafted against fork sha:** `b4177c1d8d2e995717a138ef2808c7387f79a32d` (tag `v3.3.0`, 2026-05-06)
**Target upstream sha:** `3f970a9` (tag `v3.7.1`, 2026-05-11)

> Provenance note: every fact in §1 is grounded in a `WebFetch` against the
> specific upstream commit URL on github.com. Inferences (where a commit body
> could not be fully retrieved or where field-level detail is extrapolated)
> are flagged inline with `(inferred ...)`.

---

## 0. Pre-flight

- [x] Fork sha confirmed: `b4177c1` (`v3.3.0`) — fork is pristine, no
      Richelyn-authored commits exist on `main`.
- [x] Upstream target: `3f970a9` (`v3.7.1`), 2026-05-11.
- [x] Default branch: `main`.
- [x] **Commit count correction:** the orchestration brief said
      "10 commits / 5 minor versions ahead." The actual count from
      `git log main..upstream/main` will be **12 commits** — the brief
      omitted `ca3a4e2` (chore release prep for v3.5.0) and `8b83f7e`
      (feat(autoloop): S7 backend SSE/HTTP API). Both are real upstream
      ancestors of `3f970a9`. Verify locally with:
      `git log --oneline main..upstream/main | wc -l` (expect `12`).
- [x] No v3.4 tag exists upstream — upstream jumped v3.3.0 -> v3.5.0
      directly. The opencode work *is* v3.4-grade scope but was shipped
      as part of v3.3.0 in the fork's current tip.

**Operator pre-flight checks (run before the merge):**

1. `node --version` >= 22.0.0 (package.json `engines.node`).
2. `clawo serve` starts cleanly on the current `v3.3.0` checkout and
   `curl http://localhost:<port>/health` returns 200. Capture the
   working port — auth behaviour changes in step 1.4 below.
3. `npm ci && npm run build && npm test` is green at `b4177c1`.
   Recorded test count baseline: needed for §5 delta check.
4. `git remote -v` shows `upstream` pointing at
   `https://github.com/Enderfga/claw-orchestrator.git`. If not:
   `git remote add upstream https://github.com/Enderfga/claw-orchestrator.git`.
5. Working tree is clean: `git status --porcelain` empty.

---

## 1. Per-commit risk dossier

Commits listed oldest-first (the order they will be replayed during a
fast-forward merge). Tier classification follows the user's framework:
**T1** = docs / pure version bump, **T2** = touches git/shell/POSIX/
crypto/protocols/regex/auth (mandatory Codex cross-family review),
**T3** = subsystem behaviour change requiring functional validation.

| # | sha       | scope            | tier | risk     | summary | rollback hint |
|---|-----------|------------------|------|----------|---------|---------------|
| 1 | `8b83f7e` | autoloop+server  | T3   | low      | feat(autoloop) S7: backend SSE/HTTP API. Adds 4 GET endpoints under `/autoloop/v2/*` (later renamed in commit 3). +108 lines, `src/embedded-server.ts` only. | Revert single file. |
| 2 | `ca3a4e2` | release prep     | T1   | none     | chore(release): prep v3.5.0 — 3-agent architecture. Only `CHANGELOG.md`, `package.json` version bump, and `skills/references/autoloop.md` docs. 210/+2/-files=3. | Revert; no code. |
| 3 | `57baece` | autoloop refactor| T3   | **HIGH** | Collapse v1/v2 -> single autoloop. **Deletes `src/autoloop/v1/`**, promotes `v2/` to `autoloop/`. **Renames API paths: `/autoloop/v2/*` -> `/autoloop/*`**. **Breaks persisted state from v3.4.x ledgers** (`tasks/<id>/state.json` schema differs; no migration). Removes type exports `AutoloopRunner`, `GoalSpec`, `GateSpec`, `ScalarSpec`, `AutoloopPhase`, `RatchetOutput`. 31 files, +539/-3,858. | Cherry-pick revert risky (other commits depend on new paths). Prefer full merge rollback per §6. |
| 4 | `a890af9` | dashboard        | T3   | low      | feat(dashboard): embedded `/dashboard` page (autoloop + council tabs). Vanilla HTML/CSS/JS, **no new deps**. Adds SSE routes under `/council/<id>/events`. 6 files, +1,059/-4. | Revert; isolated. |
| 5 | `fce43b0` | server bugfix    | T2   | low      | fix(server): `/autoloop/<id>/{state,push_log,events}` returned 404. Regex still had stale `/v2/` after #3's path rename. `src/embedded-server.ts` +3/-3 lines. **T2 because it modifies route regex** — must verify no over-match. | Trivial revert. |
| 6 | `4893df7` | autoloop         | T3   | medium   | feat(autoloop): auto-compact on context-budget threshold. New `dispatcher.maybeCompact()`. Defaults: Planner 80%, Coder 70%, Reviewer 70%. 30s cooldown. Dispatches Claude Code `/compact` slash command. New SSE event type `compact`. **Default-on for all operators** — affects every running autoloop. 5 files, +128/-1. | Revert; check no other commits reference `compactThresholds`. |
| 7 | `acd28c8` | autoloop notify  | T2   | medium   | refactor(autoloop): notify recipients via env vars `AUTOLOOP_WECHAT_RECIPIENT` / `AUTOLOOP_WECHAT_ACCOUNT` / `AUTOLOOP_WHATSAPP_RECIPIENT`. **Adds `tasks/` to `.gitignore`** (relevant to where THIS runbook lives — see §9 Q1). Unset channels silently skipped. **Behaviour change** for operators who had recipients hardcoded. 5 files. | Revert; restore hardcoded path. |
| 8 | `54d25b7` | release prep     | T1   | none     | chore: release 3.5.5. `CHANGELOG.md` +51/-5, `package.json` version bump only. (Despite the release-prose summary, the diff itself is metadata-only — code changes were in earlier commits.) | Revert; metadata. |
| 9 | `d0b02a8` | server auth      | **T2**| **HIGH**| fix(server): require auth by default. Embedded HTTP server auto-generates a 32-byte token at startup, writes `~/.openclaw/server-token` mode 0600. **All non-`/health` routes now require `Authorization: Bearer <token>` or `clawo_auth=<token>` cookie**. New env vars `OPENCLAW_SERVER_TOKEN` (set value or sentinel `disabled`) and `CLAWO_AUTH_TOKEN` (CLI override). `bin/cli.ts` reads token automatically. **Closes #61, version-bumped to 3.5.6 in this commit.** | Cherry-pick revert possible; restores pre-auth behaviour. **DO NOT revert in production** — restores known vulnerability. |
| 10| `bd89ac0` | autoloop         | T3   | medium   | feat(autoloop): correctness fixes + frozen reviewer memory + phase-error circuit (v3.6.0). **Adds `schema_version: 1` to all ledger JSON artifacts** (`directive.json`, `eval_output.json`, `verdict.json`). New circuit breaker (3 consecutive `phase_error` -> auto-terminate). Stall detector (30 min idle). `decisions.jsonl` audit trail. `update_push_policy` cannot silence `on_phase_error` / `on_decision_needed` (silently stripped). 13 files, +1,100/-58. | Revert affects autoloop schema — verify no in-flight runs. |
| 11| `926140f` | mcp server       | T3   | medium   | feat(mcp): expose tools as MCP server (v3.7.0). New `bin/mcp-server.ts` (+177). Adds `clawo-mcp` bin (re-exports all 41 tools over MCP stdio). **Pulls in `@modelcontextprotocol/sdk` as a new runtime dependency.** New env vars `CLAWO_MCP_TOOLS` (allowlist) and `CLAWO_NO_EMBEDDED_SERVER` (suppress HTTP server in MCP mode). 8 files, +608/-106. | Revert; new bin not consumed by existing flows. |
| 12| `3f970a9` | regex/security   | **T2**| medium   | fix: use RE2 for user-supplied regex in `/session/grep` (v3.7.1). Replaces V8 `RegExp` with `re2` in `validateRegex` and `grepSession`. **New runtime dependency `re2: ^1.24.0` (native addon — requires Node build toolchain on install).** **RE2 does not support PCRE-only features (lookbehind, backreferences)** — operator regex using these will now throw at compile time. 6 files, +178/-21. | Revert; restores ReDoS exposure. |

**Observed vs inferred (full list):**

- All 12 file-counts and line deltas above were **observed** via per-commit
  WebFetch against `github.com/Enderfga/claw-orchestrator/commit/<sha>`.
- Commit #7 (`acd28c8`) full diff details for `package.json` /
  `package-lock.json` line counts were **inferred** from the
  WebFetch-reported aggregate `+616/-624` and the explicit changelog
  body — individual file-level lockfile delta not enumerable from the
  rendered commit page.
- Commit #3 (`57baece`) "Removes type exports" list was **observed** from
  the commit changelog body, not from reading each file's diff line-by-line.
- The `re2` package version `^1.24.0` for commit #12 was **observed** from
  the changelog body in the commit page.

---

## 2. Conflict prediction

Fork's `main` is pristine (`b4177c1` = upstream `v3.3.0`). No
Richelyn-authored commits ever touched any file. **Zero textual
conflicts expected.** A clean fast-forward merge is the expected outcome.

**Verification command (run before the merge):**

```bash
git fetch upstream
git merge-base main upstream/main           # should print b4177c1d8d2e995717a138ef2808c7387f79a32d
git log --oneline main..upstream/main | wc -l   # should print 12
git log --oneline upstream/main..main | wc -l   # should print 0 (fork has no divergent commits)
```

If `upstream/main..main` returns anything non-empty, **abort and
re-investigate** — the assumption of a pristine fork has been
invalidated since this runbook was authored.

---

## 3. Sync sequence (verbatim git commands)

Run from a clean working tree on the fork clone:

```bash
cd <fork-clone-path>

# 3.1 Confirm remote setup
git remote -v
# Expect:
#   origin    git@github.com:richelynscott/claw-orchestrator.git (fetch/push)
#   upstream  https://github.com/Enderfga/claw-orchestrator.git  (fetch/push)
# If upstream missing:
#   git remote add upstream https://github.com/Enderfga/claw-orchestrator.git

# 3.2 Fetch upstream and confirm shape
git fetch upstream
git log --oneline main..upstream/main         # expect 12 lines, oldest=8b83f7e, newest=3f970a9
git log --oneline upstream/main..main         # expect 0 lines

# 3.3 Ensure we're on the fork's main, up-to-date with origin
git checkout main
git pull --ff-only origin main

# 3.4 Capture pre-merge sha for rollback safety (see §7 item 1)
PRE_MERGE=$(git rev-parse HEAD)
echo "Pre-merge sha: $PRE_MERGE"   # expect b4177c1d8d2e995717a138ef2808c7387f79a32d

# 3.5 Merge upstream with --no-ff to leave an explicit sync-event commit
#     for papa-git provenance trailers to anchor on.
git merge --no-ff upstream/main \
  -m "merge: sync upstream v3.3.0 -> v3.7.1 (12 commits)" \
  -m "Runbook: tasks/SYNC_RUNBOOK_v3.3-to-v3.7.1_2026-05-12.md"

# 3.6 If by chance there are conflicts (not expected), STOP and inspect:
#   git status
#   git diff --diff-filter=U
# Resolve each file by preferring upstream (since fork has no Richelyn changes):
#   git checkout --theirs <file> && git add <file>
# Then: git commit --no-edit

# 3.7 Reinstall deps (re2 is native, must rebuild)
rm -rf node_modules dist
npm ci

# 3.8 Build + lint + format + test gate (all must pass before pushing)
npm run build
npm run lint
npm run format:check
npm test                # vitest run; record test count for §5 baseline check

# 3.9 Push the merged main
git push origin main

# 3.10 Tag the fork's local v3.7.1 baseline (so we can rollback to a known
#      good point later). Use the fork-suffixed tag to avoid clashing with
#      upstream.
git tag -a v3.7.1-fork -m "fork sync to upstream v3.7.1 (sha 3f970a9)"
git push origin v3.7.1-fork
```

**Why `--no-ff` and not a fast-forward:** the fork is pristine *today*,
but the user's multi-agent process expects an explicit "sync event"
commit so papa-git provenance trailers can anchor on it. A pure
fast-forward would leave no audit point.

---

## 4. Breaking-change checklist

Operator-facing breaking changes to validate **before** declaring the
sync complete.

### 4.1 Server auth required by default (commit #9, `d0b02a8`)

`clawo serve` no longer accepts unauthenticated requests on any route
except `/health`. After the merge:

- **First-run behaviour:** server auto-generates a 32-byte hex token at
  startup, writes `~/.openclaw/server-token` (mode 0600). CLI
  (`bin/cli.ts`) reads it automatically.
- **Existing scripts / curl one-liners that hit the embedded HTTP
  server will return 401** until they supply
  `Authorization: Bearer $(cat ~/.openclaw/server-token)` or set
  `OPENCLAW_SERVER_TOKEN=disabled` (single-user opt-out, prints a
  loud warning).
- **Validation:**
  ```bash
  # Confirm token file is created with strict mode
  ls -l ~/.openclaw/server-token   # expect -rw-------
  # Confirm authenticated request works
  curl -fsS -H "Authorization: Bearer $(cat ~/.openclaw/server-token)" \
       http://localhost:<port>/autoloop/list
  # Confirm unauthenticated request is rejected
  curl -fsS -o /dev/null -w "%{http_code}" http://localhost:<port>/autoloop/list
  # expect 401
  ```

### 4.2 Autoloop architecture collapse (commit #3, `57baece`)

- `src/autoloop/v1/` no longer exists. Any imports referencing it will
  fail at build time (the fork has none — confirmed via `grep` on
  pristine tree).
- `tasks/<id>/state.json` schema changed. **Existing autoloop runs
  that were started under v3.3.0 cannot be resumed** under v3.6.x+.
  Drain or terminate any in-flight runs before merging.
- API path rename: any external caller (Hermes? cc_gateway?) that hits
  `/autoloop/v2/list` etc. will get 404. **Search the user's
  downstream consumers before merge.** This runbook scope is fork-only,
  so the search is **out of scope here** but the operator MUST do it.

### 4.3 RE2 regex replaces Node `RegExp` for `/session/grep` (commit #12, `3f970a9`)

- Any operator-supplied pattern using lookbehind `(?<=...)` or
  backreferences will **throw at compile time** (observed from the
  commit body: "RE2 does not support a handful of PCRE-only features
  (lookbehind, backreferences)"). Lookahead `(?=...)` status was
  **not** explicitly confirmed in the commit body — RE2 historically
  does not support lookahead either, so treat as unsupported until
  verified on the live build (see §7 item 3).
- Backreferences (`\1`, `\2`) **will throw at compile time**.
- **Validation:** run any saved regex playbooks the user has against
  the new endpoint:
  ```bash
  curl -fsS -H "Authorization: Bearer $TOKEN" \
       -X POST http://localhost:<port>/session/grep \
       -d '{"pattern":"<your-existing-pattern>","session":"<name>"}'
  # 400 with "unsupported regex feature" => migrate the pattern
  ```
- `re2` is a **native addon** — first `npm ci` after merge will compile
  C++. Ensure `python3`, `make`, and a C++ toolchain are on the host.

### 4.4 Auto-compact dispatched by default (commit #6, `4893df7`)

- Every autoloop agent now receives a `/compact` slash command when
  context% crosses Planner 80% / Coder 70% / Reviewer 70%.
- The compaction is silent from the operator's perspective but emits
  a `compact` SSE event. **If the operator's downstream UI subscribes
  to `/autoloop/<id>/events` and doesn't tolerate unknown event types,
  it will error.** Update consumers first.
- Override via `ClaudeAgentDispatcherConfig.compactThresholds` at
  programmatic-API call sites. No env var.

### 4.5 Notify recipient env vars (commit #7, `acd28c8`)

- If the user previously hardcoded recipients in any local config, the
  values are now **read from env at call time**:
  - `AUTOLOOP_WECHAT_RECIPIENT`
  - `AUTOLOOP_WECHAT_ACCOUNT`
  - `AUTOLOOP_WHATSAPP_RECIPIENT`
- Unset channels are **silently skipped** — no error, no warning. If
  the user previously relied on a fallback chain reaching email, that
  still works; if they relied on a *specific* channel firing, it now
  silently no-ops.

### 4.6 MCP server new bin (commit #11, `926140f`)

- New `clawo-mcp` binary is published. No existing `clawo` invocation
  changes. Risk is low *unless* the user's PATH has a stale `clawo-mcp`
  shim from a parallel project — verify with `which -a clawo-mcp`.
- New env var `CLAWO_NO_EMBEDDED_SERVER=1` is set internally when MCP
  mode is active. If the user manually sets this in their shell rc,
  `clawo serve` will start without the HTTP server. Document this.

---

## 5. Post-merge test pyramid

Execute in this exact order. Stop at the first failure and consult §6.

### Tier 0 — Static gates

- [ ] `npm run build` exits 0.
- [ ] `npm run lint` exits 0.
- [ ] `npm run format:check` exits 0.
- [ ] `npm test` exits 0. **Expect ~501 tests passing** (per commit #6
      changelog body — observed). Record actual count; flag if delta.

### Tier 1 — Claude engine smoke

- [ ] `clawo serve` starts; `curl -H "Authorization: Bearer $(cat ~/.openclaw/server-token)" http://localhost:<port>/health` returns 200.
- [ ] `clawo session-start smoke-claude --engine claude --cwd /tmp/sandbox`
- [ ] `clawo session-send smoke-claude "respond with the literal word OK"` returns within 30s; output contains `OK`.

### Tier 2 — Opencode engine smoke

**Risk gate.** Opencode was added in `v3.3.0` (already in fork tip). It
has *not* been re-validated against the v3.5-v3.7 autoloop refactor.

- [ ] `which opencode` resolves (>= 1.1.40 per README compat matrix).
- [ ] `clawo session-start smoke-opencode --engine opencode --cwd /tmp/sandbox`
- [ ] `clawo session-send smoke-opencode "say hi in 3 words"` — expect
      a 3-word reply within 60s and token usage captured (non-zero
      `input`/`output` in the session inbox payload).

### Tier 3 — Dashboard

- [ ] In a browser: `http://localhost:<port>/dashboard?token=$(cat ~/.openclaw/server-token)`
      — should set `clawo_auth` cookie and render Autoloop + Council
      tabs without console errors.
- [ ] Start a trivial autoloop run; confirm the 3-pane view (Planner /
      Coder / Reviewer) populates and SSE events stream.

### Tier 4 — MCP server (v3.7.0)

- [ ] `clawo-mcp --help` exits 0 (or prints schema if no `--help` flag).
- [ ] Spawn `clawo-mcp` as a stdio MCP server from a minimal test
      harness; verify it responds to `tools/list` with 41 entries.
      Confirm `CLAWO_NO_EMBEDDED_SERVER` is set internally (i.e.,
      no port is bound when `clawo-mcp` runs).
- [ ] Run with `CLAWO_MCP_TOOLS=session_start,session_send` and
      verify `tools/list` now returns exactly 2 entries.

### Tier 5 — RE2 regex (v3.7.1)

- [ ] POST a known-good simple pattern (`hello`) to `/session/grep` —
      200 with matches.
- [ ] POST a backreference pattern (`(.)\1`) — expect a structured
      400 error, *not* a 500.

---

## 6. Rollback procedure

If any test in §5 fails and triage exceeds the operator's time budget,
rollback to pre-merge state. **Order matters.**

### 6.1 Local rollback (before `git push origin main`)

```bash
# Prefer the explicit pre-merge sha captured in §3.4 over ORIG_HEAD
# (ORIG_HEAD is clobbered by any subsequent ref-moving command).
git reset --hard "$PRE_MERGE"        # restores main to b4177c1
# Confirm:
git rev-parse HEAD                   # expect b4177c1d8d2e995717a138ef2808c7387f79a32d
rm -rf node_modules dist && npm ci   # restore v3.3.0 deps (no re2 native build)
```

### 6.2 Remote rollback (after push, before downstream consumers cut over)

```bash
# Confirm origin/main is the bad merge sha (NOT b4177c1)
git fetch origin
git log -1 origin/main

# Use --force-with-lease (refuses if origin moved since fetch).
# NEVER use --force without --with-lease.
git push --force-with-lease origin main:main
# If --force-with-lease refuses, someone else pushed during your window:
#   pull, re-merge, re-test, do NOT escalate to --force.

# Drop the failed sync tag if you pushed it:
git push origin :refs/tags/v3.7.1-fork
git tag -d v3.7.1-fork
```

### 6.3 Cherry-pick partial rollback (rare)

If one specific commit broke and the rest are good, prefer a
**forward-fixing revert** over rewinding:

```bash
git revert -m 1 <merge-sha>       # reverts whole merge as one commit
# OR cherry-revert a single upstream commit (only safe for #1, #5, #11, #12 — others have cross-dependencies)
git revert <bad-sha>
```

For commits #3, #6, #9, #10 — cross-dependencies exist (e.g., #5
depends on #3's path rename). **Cherry-pick revert of those is
high-risk; prefer full §6.2.**

---

## 7. Codex adversarial review checklist

Items below are pre-staged for the mandatory cross-family review. All
are **substantive**, not epistemic.

1. **§3.5 uses `--no-ff` and §6.1 captures `$PRE_MERGE` explicitly,
   not `ORIG_HEAD`.** Is `$PRE_MERGE` correctly captured *before*
   the merge, *after* a clean `git pull --ff-only`? Yes — §3.4 runs
   the capture immediately after §3.3's pull. Confirm no shell new
   session is opened between §3.4 and §6.1 (e.g., if the operator
   closes the terminal and resumes later, `$PRE_MERGE` is lost —
   recover by `git reflog | grep "checkout: moving from"` and use
   the sha before the merge).
2. **§4.1 says "CLI reads token automatically".** What happens if the
   operator runs `clawo serve` as user A (token file owned by A, mode
   0600) and then runs `clawo session-send` as user B on the same host?
   B cannot read A's token file. Is this a documented limitation or
   does the CLI fall back to env? The commit body says `bin/cli.ts`
   reads "env (CLAWO_AUTH_TOKEN / OPENCLAW_SERVER_TOKEN) or the file"
   — order matters: confirm env wins so cross-user invocation has a
   path that doesn't require chmod'ing the token file.
3. **§4.3 says lookbehind is unsupported in RE2.** Lookahead status was
   *inferred* (treated as unsupported conservatively). RE2 actually
   supports neither lookahead nor lookbehind. Confirm by reading
   `node_modules/re2/README.md` after install and update §4.3.
4. **§5 Tier 4 says "verify it responds to `tools/list` with 41
   entries".** The 41-tool number comes from the commit body of #11.
   But commit #11 was authored before the RE2 commit (#12) which only
   changes regex internals, not tool count. Still 41 in v3.7.1? Yes
   (inferred — no commit between #11 and #12 adds or removes a tool).
   Verify with the actual `tools/list` response and update the runbook
   if different.
5. **§5 Tier 2 (opencode smoke).** The opencode engine was added in
   v3.3.0 and the fork already has it, but the autoloop refactor (#3)
   touched dispatcher/runner. Has anyone driven opencode *through
   autoloop* (as opposed to a bare session) in upstream? If not, the
   user's first opencode-via-autoloop run will be a first-of-kind test
   — flag in §9 as Q5.
6. **§4.2 says "search the user's downstream consumers before merge"
   but declares it out of scope.** This is the single biggest fork-
   boundary risk — Hermes Agent (mentioned in the brief) may hit
   `/autoloop/v2/*` paths. Should the runbook hard-block on producing
   evidence (a grep across cc_gateway and hermes-agent) before the
   merge step, even though those repos are "out of scope"?
7. **§3.7 `rm -rf node_modules dist`.** Aggressive; if `dist/` is
   gitignored and `node_modules/` is gitignored (confirmed yes from
   `.gitignore` content), this is safe. But if the operator has any
   `dist/`-resident scratch files (uncommon but possible), they'll be
   lost. Worth softening to `npm ci --force` and only rebuilding
   `dist/` via `npm run build`?
8. **§6.2 uses `--force-with-lease` correctly.** But it does NOT
   address the case where the bad merge has *already* been deployed
   to a downstream `clawo install.sh` consumer. A force-push to `main`
   doesn't unbreak whatever already installed from the bad sha. Add
   a "if any downstream installed during the bad window, advise them
   to reinstall from `v3.7.1-fork` once the rollback is undone" line.
9. **Native addon hazard.** Commit #12 adds `re2` (native). The user's
   CI matrix is not enumerated in the runbook. If CI runs on a node
   image without `python3`/`make`/`g++`, `npm ci` will fail on first
   run after merge. §0 pre-flight should include a "build-tools
   present" check, not just `node --version`.
10. **`tasks/` directory and `.gitignore` collision.** Commit #7
    (`acd28c8`) adds `tasks/` to upstream `.gitignore`. This runbook
    file lives at `tasks/SYNC_RUNBOOK_v3.3-to-v3.7.1_2026-05-12.md`.
    **The file will be committed cleanly today (because the fork's
    current `.gitignore` does NOT yet ignore `tasks/`)**, but after
    the merge lands, the rule will exist and any future file under
    `tasks/` will be silently ignored. Is the intent for sync runbooks
    to persist in the repo? If yes, add `!tasks/SYNC_RUNBOOK_*.md` to
    `.gitignore` in the merge-resolution step, OR move the file to
    `docs/` (but `docs/` is also gitignored). The pragmatic fix is to
    move sync runbooks to `.github/RUNBOOKS/` or similar.
11. **Tier classification of commit #5 (`fce43b0`).** Marked T2 because
    it changes route regex. Reasonable but could also be T3 (just
    string-level bugfix, no protocol surface change). Defending T2:
    a malformed regex change could mis-route auth-gated traffic to a
    non-auth path. Keep T2.
12. **Tier classification of commit #9 (`d0b02a8`).** Marked T2 + HIGH.
    This is correct AND undersold — token is written via `fs.writeFile`
    with mode 0600. Symlink-attack safety not enumerated in the commit
    body (inferred). The Codex review should ask: does `~/.openclaw/`
    creation use `mkdir` with `recursive: true` and what mode? If the
    parent dir is mode 0755 with a world-writable predecessor, the
    0600 file mode doesn't protect against TOCTOU on the directory.

---

## 8. Tier classification (summary)

Per the user's framework:

- **This runbook PR itself: T1.** Adds a markdown file under `tasks/`.
  No code, no shell, no protocol surface changed by the PR. Runtime
  risk: zero.
- **Executing the runbook (i.e., the merge itself): T2.** Bundles
  multiple T2 upstream commits (#5 route regex, #9 server auth, #12
  RE2 regex) plus a T3 autoloop refactor (#3) with breaking schema.
  Mandatory Codex cross-family review of the *merge commit* before
  `git push origin main`.

---

## 9. Open questions for the user

1. **`tasks/` gitignore collision.** After merge, `tasks/` will be
   gitignored. Should we (a) move this runbook to a non-gitignored
   location pre-merge, (b) add a `!tasks/SYNC_RUNBOOK_*.md` exception
   during merge resolution, or (c) accept that sync runbooks live
   only on their PR branch and are gone from `main` after merge?
2. **Downstream consumers of `/autoloop/v2/*` paths.** Does hermes-agent
   or cc_gateway hit these? The path rename in commit #3 will 404 them
   silently. The brief says fork-only, but this leaks across repos —
   confirm scope.
3. **Native build toolchain on operator host.** Is `python3 + make +
   g++` present on the box where `npm ci` will run post-merge? If not,
   `re2` compilation will fail and the merge will appear to succeed
   while `npm test` errors at first import.
4. **Token file ownership / multi-user host.** Does the operator run
   `clawo serve` and CLI calls as the same UID? If not, see §7 item 2.
5. **Opencode-via-autoloop validation.** Has anyone (upstream or fork)
   tested driving the `opencode` engine through the new 3-agent
   autoloop architecture (not just through bare sessions)? If not,
   plan extra contingency time on the first run.

---

*End of runbook.*
