---
name: aep-implement-epic
description: 'Autonomous epic implementation pipeline with multi-epic support. Use when the user says "implement epic" or "run the epic pipeline".'
---

## Overview

Orchestrates end-to-end implementation of one or more epics by sequentially running `/aep-implement-story` for each pending story. Discovers stories from sprint-status, spawns each through a fresh `claude -p` subprocess, verifies completion via triple-signal checks (sprint status + quality report + CI), and halts on any failure. Done stories are skipped automatically, making re-runs idempotent and safe.

**Syntax:** `/aep-implement-epic <epic-ids>` (e.g. `1` or `1,2,3`)

## On Activation

1. Load config from `{project-root}/aep.config.json`. If the file does not exist, use defaults for all values. If it exists but is missing keys, use defaults for the missing keys only. All paths are relative to project root.

   Defaults:
   - `planning_artifacts`: `_bmad-output/planning-artifacts`
   - `implementation_artifacts`: `_bmad-output/implementation-artifacts`
   - `second_opinion_api_key`: `""` (blank = second opinion disabled)
   - `docs_site`: `""` (blank = docs step skipped)

   Map to internal variables:
   - `second_opinion_api_key` is non-empty → `second_opinion_provider = "deepseek"`, `second_opinion_available = true`, `second_opinion_api_key = <value>`
   - `second_opinion_api_key` is empty → `second_opinion_provider = "none"`, `second_opinion_available = false`
   - `docs_site` is non-empty → `docs_mode = "auto"`, `docs_site_content_path = <value>`
   - `docs_site` is empty → `docs_mode = "skip"`

2. Resolve derived paths:
   - `sprint_status_file`: `{implementation_artifacts}/sprint-status.yaml`
   - `story_location`: `{implementation_artifacts}/stories`
   - `quality_report_location`: `{implementation_artifacts}/quality-reports`
   - `epics_source`: `{planning_artifacts}/epics.md`

3. **Build project context.** Read `{project-root}/CLAUDE.md` and `{planning_artifacts}/architecture.md`. Extract a compact project context summary (~200 words max) covering: project name, toolchain/package manager, app/package structure, test commands, and key conventions. Store as `{{project_context}}` for injection into sub-agent prompts.

4. Proceed to `references/epic-orchestrator.md`.
