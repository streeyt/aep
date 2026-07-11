# Autonomous Epic Pipeline — Orchestrator Workflow v2

**Role:** Loop `/aep-implement-story` across pending stories in one or more epics, clearing context between stories via fresh `claude -p` sub-processes.

> **Contract with inner workflow:**
> 1. `claude -p "/aep-implement-story <N>-<X>"` runs the full pipeline end-to-end.
> 2. On success, sprint-status shows the story as `done`.
> 3. On success, a quality report exists containing `**Overall Gate Status:** PASSED` or `PASSED_WITH_CONCERNS`.
> 4. On success, CI passed for a non-`[skip ci]` commit touching the story's code.
>
> If all three signals agree, the story is complete. Otherwise halt and alert the user.

---

## Reliability rules (learned from Epic RM-P2 — MANDATORY)

These override the default templates below wherever they conflict. Each maps to an RM-P2 retro action item.

**R1 — The orchestrator OWNS the second opinion (retro P1).** Do NOT trust the story subprocess's own DeepSeek review. After Phase 2, VERIFY the review actually completed: the saved response must have `.model == "deepseek-v4-pro"` AND `finish_reason == "stop"` AND non-empty content. If the subprocess DEFERRED it (report says "orchestrator runs it separately"), TRUNCATED it (`finish_reason == "length"` / empty content), or DOWNGRADED a finding on "consistent-with-an-existing-pattern" grounds (CLAUDE.md forbids that downgrade when the pattern is a real bug), the orchestrator MUST run DeepSeek itself via curl on the impl diff, adjudicate, and apply legitimate HIGH/MEDIUM fixes before accepting the gate. In RM-P2 this caught 2 HIGH bugs (booking-reschedule TOCTOU, cross-user cache leak) + a cross-tenant IDOR that the subprocess gates missed or mis-graded.

**R2 — Verify "built-but-not-connected" premises BEFORE the run (retro P2).** For any "wire the existing X" story, cheaply confirm X actually works end-to-end first: is the resolver signature real and callable by the client? is the backing data populated? does the required service/library exist? If it's a hollow shell, HALT for a scope decision (descope vs full build) — do NOT let a worker spend a full run discovering the premise is false. In RM-P2, `semanticSearch` was a hollow shell (raw-vector resolver, no embedding service, never-populated column) — 1 of 8 audit premises was wrong, and it was the highest-value story.

**R3 — Commit early; salvage SAFELY (retro P3).** Instruct workers to commit the implementation the MOMENT it is green (before the quality gate), so a mid-gate death loses nothing. On a subprocess death with uncommitted work, the orchestrator commits the recovered work to a throwaway WIP branch IMMEDIATELY (`git branch wip/<story>; git add -A; git commit`), verifies (tsc/lint/tests), THEN brings it onto main — NEVER `git stash --staged`. In RM-P2.6 `git stash --staged` mis-behaved and reverted the staged work; it was recovered only from a dangling stash commit found via `git fsck`. Don't rely on that.

**R4 — Stable subprocess launch (retro P4).** Do NOT pin `ANTHROPIC_AUTH_TOKEN` on long runs: the keychain token rotates and the pinned copy 401s ~20 min in. Launch `claude -p` with plain keychain auth (re-read fresh per launch; keep the orchestrator quiet during a run so it doesn't race the token refresh). Append this to EVERY spawned prompt: "work directly; do NOT spawn subagents / the Task tool (they stalled 15+ min and killed runs); use ONLY the MCP tools the project's CLAUDE.md permits or mandates (e.g. the codebase-memory code-discovery MCP — use it FIRST for code search per CLAUDE.md), and avoid other/heavyweight MCP servers on long runs; otherwise plain Read/Grep/Glob/Edit/Bash; scope large Reads with offset/limit." On an account 429 / session limit, cooldown + a tiny probe (`claude -p "Reply READY"`) rather than retry-spam; pace ONE subprocess at a time. See the [[aep-429-and-token-pin-gotchas]] memory.

---

## Pre-Flight: Verify Dependencies

<action>**Check required files.** Verify each exists. Collect any missing into `{{missing_deps}}`:

| File | Required by |
|------|------------|
| `{project-root}/.claude/skills/bmad-create-story/SKILL.md` | Story pipeline Phase 1 (create story) |
| `{project-root}/.claude/skills/bmad-dev-story/SKILL.md` | Story pipeline Phase 2 (implementation) |
| `{project-root}/.claude/skills/aep-post-story-quality/SKILL.md` | Story pipeline Phase 3 (quality gate, replaces v5 Steps 4a/4b/4c/7) |
| `{project-root}/CLAUDE.md` | All phases (project context) |
| `{{sprint_status_file}}` | Epic/story discovery |
</action>

<check if="missing_deps is not empty">
  <action>**HALT:**

  ```
  **AEP Pre-Flight Failed — Missing Dependencies**

  The following required files were not found:
  {{for each missing: - {{file}} (needed for {{required_by}})}}

  To fix:
  1. Install the BMad framework: https://github.com/bmad-artifacts/bmad-agent
     Ensure Core, BMM, and TEA modules are installed.
  2. Create a CLAUDE.md at project root with your project rules and toolchain.
  3. Run /aep-setup to configure AEP.
  ```
  </action>
</check>

<action>**Check docs-site prerequisites** (only when `docs_mode` from customize.toml is not `"skip"` AND `docs_site_content_path` is configured and non-empty).

1. Verify `{project-root}/{{docs_site_content_path}}/` exists on disk. If missing -> **HALT:** "Docs site content path '{{docs_site_content_path}}' does not exist. Either create the directory, update `docs_site_content_path` in customize.toml, or set `docs_mode = \"skip\"` to disable documentation."
2. Check for Nextra installation: look for `nextra` in the nearest `package.json` to `{{docs_site_content_path}}` (e.g. `apps/docs-site/package.json`). If not found -> **HALT:** "AEP's documentation step requires Nextra (https://nextra.site). No `nextra` dependency found near '{{docs_site_content_path}}'. Either install Nextra or set `docs_mode = \"skip\"` in customize.toml."

If `docs_site_content_path` is blank or `docs_mode` is `"skip"`, skip this check entirely.
</action>

---

## Resolved Paths

- `{{sprint_status_file}}` — resolved from config during On Activation
- `{{story_location}}` — resolved from config during On Activation
- `{{quality_report_location}}` — resolved from config during On Activation
- `{{epics_source}}` — resolved from config during On Activation

---

## Inputs

**Required:** `<epic-ids>`

- `<epic-ids>` — one or more epic identifiers, comma-separated. Case-insensitive.

Examples:
```
/aep-implement-epic 1
/aep-implement-epic 1,2,3
/aep-implement-epic 2
```

---

## Step 1: Validate Inputs

**Goal:** Confirm target epics exist and have work remaining.

<action>Parse the input. Extract `{{epic_ids_raw}}` (comma-separated string).</action>

<action>Read `{{sprint_status_file}}`. If missing → **HALT:** "Sprint-status file not found."</action>

<action>Parse `{{epic_ids_raw}}` into a list. For each:
- Lowercase, strip any `epic-` prefix, then prepend `epic-`.
- Store as `{{epic_keys}}` list (e.g. `["epic-1", "epic-2", "epic-3"]`).
- Store bare ids as `{{epic_ids}}` list (e.g. `["1", "2", "3"]`).
</action>

<action>For each epic key, validate:
- Present in `development_status` → if not, **HALT:** "Epic `{{key}}` not found in sprint-status."
- Not already `done` → if done, skip with log: "Epic `{{key}}` already done, skipping."
</action>

<action>If ALL epics are done → **HALT:** "All specified epics are already done."</action>

### Step 1b: Epic Sequence Gate

**Goal:** Prevent out-of-order epic execution. All earlier epics must be `done` before the requested epic(s) can run.

<action>Collect every `epic-*` key from `development_status` (excluding retrospectives). These appear in file order, which is the canonical execution sequence.</action>

<action>Identify the **lowest requested epic** — the first epic in file order whose key is in `{{epic_keys}}`.</action>

<action>Scan all `epic-*` keys that appear **before** the lowest requested epic in file order. For each:
- If status is `done` → OK, continue.
- If status is `backlog` or `in-progress` → collect into `{{blocking_epics}}`.
</action>

<action>If `{{blocking_epics}}` is non-empty → **HALT:**

```
**Epic sequence violation.**

Cannot start epic {{lowest_requested_id}} — earlier epic(s) are not done:
{{for each blocker: - epic-{{id}}: {{status}}}}

Epics must be completed in order. Either:
1. Run the blocking epic(s) first: `/aep-implement-epic {{blocker_ids}}`
2. Manually mark them done if already complete: update `{{sprint_status_file}}`
```
</action>

---

## Step 2: Build Epic Queue

**Goal:** For each epic, enumerate pending stories. Present the overall plan.

<action>For each non-done epic in `{{epic_keys}}`, scan `development_status` in file order:

- Collect story keys matching `^{{epic_id}}-\d+-` (exclude the epic key itself and retrospective).
- Extract story_id from leading prefix (e.g. `1-2-setup-auth-middleware` → `1-2`).
- Split into `already_done` and `pending` lists.
</action>

<action>If an epic has zero pending stories → log: "All stories in `{{key}}` done. Epic status may need updating." Skip it.</action>

<action>Present plan:

```
**Epic Pipeline Plan**

{{for each epic}}
Epic {{epic_id}} — {{pending.length}} pending, {{already_done.length}} done
  Pending: {{pending story_ids, comma-separated}}
  Skipping: {{already_done story_ids, comma-separated}}
{{end for}}

Total: {{total_pending}} stories to process across {{epic_count}} epics.
Each story runs in a fresh Claude Code session via `claude -p`.
Stories run strictly sequentially. On any failure, the pipeline halts.

Estimated time: 20–60 minutes per story.
```
</action>

---

## Step 3: Process Stories

**Goal:** Run each pending story through the inner pipeline. Verify completion. Halt on failure.

<action>Initialize: `completed_this_run = []`, `current_epic_idx = 0`.</action>

<action>**Initialize the run-level debug log.** This captures full diagnostics for any 401 / auth / subprocess failure so root-cause is in the file, not in guesswork.

```bash
AEP_RUN_ID="$(date +%Y%m%d-%H%M%S)-$$"
AEP_LOG_DIR="{project-root}/_bmad-output/aep-debug-logs"
mkdir -p "$AEP_LOG_DIR"
AEP_LOG="$AEP_LOG_DIR/run-$AEP_RUN_ID.log"
export AEP_LOG AEP_LOG_DIR AEP_RUN_ID

# Helper: snapshot orchestrator + keychain + concurrent-claude state
aep_snapshot() {
  local tag="$1"
  {
    echo
    echo "===== [$(date -u +%FT%TZ)] $tag ====="
    echo "orchestrator_pid=$$  ppid=$PPID"
    echo "-- keychain tokens (last 6 chars only) --"
    security find-generic-password -s 'Claude Code-credentials' -a "$USER" -w 2>/dev/null \
      | python3 -c '
import json, sys, time
try:
    d = json.load(sys.stdin)["claudeAiOauth"]
    at = d.get("accessToken","")
    rt = d.get("refreshToken","")
    exp = d.get("expiresAt", 0)
    now = int(time.time()*1000)
    print(f"  accessToken  suffix=...{at[-6:]} len={len(at)}")
    print(f"  refreshToken suffix=...{rt[-6:]} len={len(rt)}")
    print(f"  expiresAt={exp}  now={now}  expired={now>exp}  ttl_s={(exp-now)//1000}")
except Exception as e:
    print(f"  keychain read failed: {e}")
'
    echo "-- other running claude processes --"
    ps -ax -o pid,etime,command | grep -E "[c]laude " | awk '{print "  pid="$1" etime="$2}'
    echo "-- ANTHROPIC_* env exported --"
    env | grep -E "^ANTHROPIC_" | sed -E 's/=(.{4}).+/=\1***/'
  } >> "$AEP_LOG" 2>&1
}

aep_snapshot "RUN_START"
echo "Aep debug log: $AEP_LOG"
```

The log path is printed once at the start. Reference it in every halt message so the user can attach it when reporting failures.
</action>

<for-each epic in non-done epic queue>
  <for-each story in pending stories for this epic>

  ### Step 3a: Phase 1 — Implementation

  **Goal:** Run story creation + implementation + commit + push in a subprocess. The quality gate runs separately in Phase 2 to avoid context exhaustion.

  <action>Log: "**[{{global_index}}/{{total_pending}}] Starting story `{{story_id}}` (epic {{epic_id}}) — Phase 1 (implementation).**"</action>

  <action>Invoke via Bash with `run_in_background: true`:
  ```
  aep_snapshot "BEFORE_SPAWN story={{story_id}} (PHASE 1)"
  SUBPROC_DEBUG_LOG="$AEP_LOG_DIR/run-$AEP_RUN_ID-story-{{story_id}}.debug.log"
  echo "  subprocess debug log: $SUBPROC_DEBUG_LOG" >> "$AEP_LOG"

  ANTHROPIC_AUTH_TOKEN="$(security find-generic-password -s 'Claude Code-credentials' -a "$USER" -w 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["claudeAiOauth"]["accessToken"])')" \
    claude -p --dangerously-skip-permissions \
      --debug api --debug-file "$SUBPROC_DEBUG_LOG" \
      "/aep-implement-story {{story_id}}

{{project_context}}

CONTEXT FROM EPIC ORCHESTRATOR:
- Sprint status file: {{sprint_status_file}}
- Story location: {{story_location}}
- Quality report location: {{quality_report_location}}
- Epics source: {{epics_source}}

NOTE: The DeepSeek API key comes from aep.config.json (`second_opinion_api_key`) at the project root — the single config source, no .env.keys. ANTI-PATTERN / HARD RULE: the second-opinion model MUST ALWAYS be 'deepseek-v4-pro'. NEVER 'deepseek-chat' and NEVER 'deepseek-v4-flash' ('deepseek-chat' silently routes to flash — weaker, no error). After the call, VERIFY the response's echoed 'model' field == 'deepseek-v4-pro'; if not, the review is invalid — re-run. Calls go directly to api.deepseek.com (no proxy)." 2>&1 | tee -a "$AEP_LOG"

  SPAWN_EXIT=${PIPESTATUS[0]}
  aep_snapshot "AFTER_SPAWN story={{story_id}} exit=$SPAWN_EXIT"

  # If the subprocess died on auth, extract the failing key suffix + nearby debug lines so the
  # root cause is in the log without needing to reproduce.
  if grep -qE "API Error: 401|Authentication Fails|authentication_failed" "$SUBPROC_DEBUG_LOG" "$AEP_LOG" 2>/dev/null; then
    {
      echo
      echo "===== AUTH FAILURE DETECTED — extracting 30 lines around first 401 ====="
      grep -nE "API Error: 401|Authentication Fails|authentication_failed|refresh_token|rotated|****[A-Za-z0-9]{4}" \
        "$SUBPROC_DEBUG_LOG" "$AEP_LOG" 2>/dev/null | head -50
      echo "===== END AUTH FAILURE EXTRACT ====="
    } >> "$AEP_LOG"
  fi
  ```

  **Why `run_in_background`:** A full story pipeline takes 20–60 min. Foreground Bash times out at 10 min.

  **Why `--dangerously-skip-permissions`:** `claude -p` is non-interactive — no human to approve prompts. The subprocess does NOT inherit parent approvals. Without this flag it halts at the first file write.

  **Why the `ANTHROPIC_AUTH_TOKEN=...` prefix — SUPERSEDED by rule R4 (RM-P2, 2026-07-09):** This prefix was originally added to prevent an OAuth-refresh race (2026-05-17). On LONG runs it BACKFIRES: the keychain token rotates and the pinned copy 401s ~20 min in (observed repeatedly in RM-P2 — e.g. rm-p2-1). **Do NOT pin the token.** Launch `claude -p` with plain keychain auth (re-read the keychain fresh per launch and keep the orchestrator quiet during a run so it doesn't race the refresh). If you keep any prefix at all, only do so for short single-story runs. See rule R4 and [[aep-429-and-token-pin-gotchas]].
  </action>

  ### Step 3b: Wait for Implementation Commit

  <action>Monitor for the implementation commit. Poll `git log --oneline -1` every 3–5 min. Look for a new commit with the story ID in the message (e.g. `feat({{story_id}}):` or `fix({{story_id}}):`).

  Once an implementation commit appears on main:
  1. Record `{{impl_commit_sha}}` — the SHA of the implementation commit.
  2. Wait up to 2 more minutes for the subprocess to continue (it may push additional commits like quality report or second-opinion fixes).
  3. If no further commits appear after 2 minutes, kill the subprocess: `kill <pid>`.
  4. Log: "**Phase 1 complete for `{{story_id}}`. Implementation commit: `{{impl_commit_sha}}`. Proceeding to Phase 2.**"

  If the background task exits on its own before the watchdog triggers, that's fine — check whether the implementation commit exists and proceed to Phase 2 either way.</action>

  ### Step 3b-watchdog: Hung Process Detection (Phase 1)

  **Context:** `claude -p` subprocesses frequently exhaust their context window during the quality gate phase (after implementation). The implementation is committed and pushed, but the process hangs or loops on context compaction.

  <action>If the background task notification has not arrived and **more than 10 minutes** have passed since the last git commit for this story:

  1. Check if an implementation commit exists: `git log --oneline -5 | grep {{story_id}}`
  2. If YES — kill the subprocess and proceed to Phase 2.
  3. If NO — continue waiting (the process is still implementing).
  </action>

  ### Step 3a-phase2: Phase 2 — Quality Gate

  **Goal:** Run the quality gate + second-opinion review in a fresh subprocess with a clean context window. This prevents the context exhaustion that occurs when running quality gate in the same session as implementation.

  <action>Log: "**[{{global_index}}/{{total_pending}}] Story `{{story_id}}` — Phase 2 (quality gate + second-opinion).**"</action>

  <action>Use the DeepSeek API key loaded from `aep.config.json` (`second_opinion_api_key`) during On Activation, available as `{{second_opinion_api_key}}`. There is no `.env.keys` / keychain lookup — the config file is the single source.

  - If `{{second_opinion_api_key}}` is non-empty → run the full Phase 2 including the DeepSeek second-opinion review below.
  - If `{{second_opinion_api_key}}` is empty (blank in `aep.config.json`, or the file is absent) → second-opinion is disabled: omit the DeepSeek step (task 6) from the spawned prompt and run the rest of the quality gate. Do NOT halt.
  </action>

  <action>Invoke via Bash with `run_in_background: true`:
  ```
  aep_snapshot "BEFORE_SPAWN story={{story_id}} (PHASE 2 — quality gate)"
  SUBPROC_P2_DEBUG_LOG="$AEP_LOG_DIR/run-$AEP_RUN_ID-story-{{story_id}}-phase2.debug.log"
  echo "  phase2 debug log: $SUBPROC_P2_DEBUG_LOG" >> "$AEP_LOG"

  ANTHROPIC_AUTH_TOKEN="$(security find-generic-password -s 'Claude Code-credentials' -a "$USER" -w 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["claudeAiOauth"]["accessToken"])')" \
    claude -p --dangerously-skip-permissions \
      --debug api --debug-file "$SUBPROC_P2_DEBUG_LOG" \
      "You are running the quality gate and second-opinion review for story {{story_id}}. The implementation is ALREADY DONE and committed (commit {{impl_commit_sha}} on main). CI will run automatically.

Your tasks:
1. Read the story spec: {{story_location}}/{{story_slug}}.md
2. Read the implementation diff: git show {{impl_commit_sha}}
3. Read CLAUDE.md for project rules (design tokens, no Convex imports, no raw errors in UI, architecture compliance)
4. Run ESLint: npx eslint . --max-warnings 0
5. Run TypeScript: npx tsc --noEmit
6. Run the DeepSeek second-opinion review via curl to api.deepseek.com
   API key: {{second_opinion_api_key}}
   ANTI-PATTERN / HARD RULE — Model: MUST be exactly 'deepseek-v4-pro'. NEVER 'deepseek-chat'. NEVER 'deepseek-v4-flash'. ('deepseek-chat' silently routes to flash — weaker model, no error.) After the call, VERIFY the response's echoed 'model' field equals 'deepseek-v4-pro'; if it is anything else the review is INVALID — discard and re-run. ('deepseek-v4-pro' is a reasoning model: read '.choices[0].message.content'; if empty, raise max_tokens to >=8000 and re-run.)
   No proxy — direct call to api.deepseek.com
7. Apply any legitimate fixes from the second-opinion (hybrid patterns with Reanimated/Animated.View are expected, NOT violations). Commit fixes with message: fix({{story_id}}): address second-opinion review findings
8. Write the quality report to: {{quality_report_location}}/story-{{story_id}}-quality-report.md
   Use the most recent quality report in that directory as format reference
9. Update sprint status for {{story_id}} to 'done' in {{sprint_status_file}} (if not already)
10. Commit and push all changes to main
11. Check CI status for the implementation commit via: gh run list --branch main --limit 3 --json headSha,conclusion --jq '.[]'
    Update the quality report with the CI result

{{project_context}}" 2>&1 | tee -a "$AEP_LOG"

  SPAWN_P2_EXIT=${PIPESTATUS[0]}
  aep_snapshot "AFTER_SPAWN story={{story_id}} PHASE2 exit=$SPAWN_P2_EXIT"
  ```

  **Why a separate subprocess:** Implementation fills the context window with file reads and edits. By the time the quality gate runs, the subprocess is in repeated context compaction and frequently hangs or loses instructions. A fresh subprocess starts with a clean context dedicated to review. Empirically validated: phase-2 retries succeed on first attempt, while single-session runs fail >50% of the time for stories with 8+ files.
  </action>

  ### Step 3b-phase2: Wait for Quality Gate Completion

  <action>Poll until the Phase 2 background process exits. Check for the quality report file every 3–5 min.

  If Phase 2 hangs (no debug log activity for 10+ minutes AND quality report exists on disk):
  1. Kill the subprocess.
  2. Proceed to triple-signal verification — the report may already be committed.
  </action>

  ### Step 3c: Triple-Signal Verification

  **Signal 1 — Sprint Status:**
  <action>Re-read `{{sprint_status_file}}`. Look up story slug. Store `{{post_status}}`.</action>

  **Signal 2 — Quality Report:**
  <action>Check `{{quality_report_location}}/story-{{story_id}}-quality-report.md`. If exists, grep for `**Overall Gate Status:** <value>` (accept both "Overall Gate Status" and "Overall Status" for backwards compat). Store `{{report_status}}`. If missing → `{{report_status}} = MISSING`.</action>

  **Signal 3 — CI Verification:**
  <action>
  1. Find latest commit touching this story: `git log --oneline -10 -- '{{story_location}}/{{story_slug}}.md'`
  2. Check commit message for `[skip ci]`. If present → `{{ci_signal}} = SKIPPED`.
  3. If no `[skip ci]`, find the CI run for that SHA via `gh run list --commit <sha>`.
  4. Check the overall run conclusion:
     ```bash
     gh run list --commit <sha> --json databaseId,conclusion --jq '.[0].conclusion'
     ```
     - conclusion == "success" → `{{ci_signal}} = PASSED`
     - conclusion == "failure" → `{{ci_signal}} = FAILED`
     - no run found → `{{ci_signal}} = MISSING`
  </action>

  **Determine outcome:**
  - **COMPLETE** if and only if: `post_status == 'done'` AND `report_status IN ('PASSED', 'PASSED_WITH_CONCERNS')` AND `ci_signal == 'PASSED'`
  - **FAILED** otherwise

  <check if="outcome == 'COMPLETE'">
    <action>Log: "**Story `{{story_id}}` complete.** status=`{{post_status}}`, report=`{{report_status}}`, CI=`{{ci_signal}}`"</action>
    <action>Append to `completed_this_run`. Continue to next story.</action>
  </check>

  <check if="outcome == 'FAILED'">
    <action>**HALT the pipeline.** Log:

    ```
    **Pipeline HALTED at story `{{story_id}}` (epic {{epic_id}}).**

    Signals:
    - sprint-status: `{{post_status}}` (expected `done`)
    - quality report: `{{report_status}}` (expected `PASSED` or `PASSED_WITH_CONCERNS`)
    - CI: `{{ci_signal}}` (expected `PASSED`)

    Diagnostics:
    - Run log: `$AEP_LOG`
    - Subprocess debug log: `$SUBPROC_DEBUG_LOG`
    - Look for `AUTH FAILURE DETECTED` block in the run log if this is a 401.

    Progress:
    - Completed this run: {{completed_this_run.length}} — {{ids}}
    - Remaining: {{remaining}} stories

    To resume: `/aep-implement-epic {{epic_ids_raw}}`
    Done stories are skipped automatically.
    ```
    </action>
    <action>**END workflow. Do NOT attempt further stories.**</action>
  </check>

  </for-each>

  <action>Log: "**Epic {{epic_id}} complete.** All {{stories.length}} stories done."</action>

</for-each>

---

## Step 4: Grand Summary

<action>Present:

```
**Epic Pipeline Complete**

| Epic | Stories Processed | Already Done | Total |
|------|------------------|-------------|-------|
{{for each epic: | {{epic_id}} | {{processed}} | {{skipped}} | {{total}} |}}

**Total:** {{completed_this_run.length}} stories processed, 0 failed.

Next steps:
- Verify epic-level statuses in `{{sprint_status_file}}`
- Consider running a retrospective for completed epics
```
</action>

---

## Failure Modes & Recovery

| Failure | Recovery |
|---------|----------|
| Unknown epic | HALT at Step 1 — user corrects input |
| Earlier epic not done | HALT at Step 1b — run blocking epic(s) first or manually mark done |
| All epics done | HALT at Step 1 — nothing to do |
| Phase 1 hangs after impl commit | Watchdog kills process, Phase 2 runs in fresh context |
| Phase 1 crashes before impl commit | HALT at Step 3c — no implementation. Fix manually, re-run. |
| Phase 2 hangs after quality report | Watchdog kills process, triple-signal check proceeds |
| Phase 2 crashes before quality report | HALT at Step 3c — report missing. Fix manually, re-run. |
| Second-opinion disabled (blank `second_opinion_api_key` in aep.config.json) | DeepSeek step skipped in Phase 2; rest of the quality gate still runs (no halt) |
| CI fails for a story | HALT at Step 3c — inner workflow should fix, but if not caught, outer detects. |
| Inner workflow skips commit/push | HALT at Step 3c — Signal 3 catches missing CI run. |

**Idempotency:** Re-running with same args is always safe. Done stories are skipped.
