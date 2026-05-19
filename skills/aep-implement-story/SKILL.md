---
name: aep-implement-story
description: 'Autonomous end-to-end story pipeline: create, implement, verify, review, fix, document, commit, quality report. Use when the user says "implement story" or "run the story pipeline".'
---

## Overview

Autonomous 12-step pipeline that takes a story from backlog to done in a single invocation. Identifies the target story from sprint-status, creates the spec, implements it, runs three parallel code reviewers (adversarial, edge-case, test quality), applies batch fixes, optionally gets a second-opinion review from an alternative LLM, runs a business logic review, generates documentation, pushes, verifies CI, and writes a quality report.

All heavy work runs in Claude Code Task sub-agents with fresh context. The orchestrator coordinates sequencing, parses structured `---RESULTS---` output from each sub-agent, and halts immediately on any failure. Fix loops are bounded. Step 4 runs three reviewers in parallel.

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
   - `architecture_doc`: `{planning_artifacts}/architecture.md`

3. Resolve customization — read `customize.toml` values (`max_fix_loops`, `second_opinion_model`, `activation_steps_*`, `persistent_facts`). Apply overrides from `{project-root}/_bmad/custom/aep-implement-story.toml` and `.user.toml` if present. Docs and second-opinion enabled/disabled state are already loaded from `aep.config.json` in step 1.

4. **Build project context.** Read `{project-root}/CLAUDE.md` and `{{architecture_doc}}`. Extract a compact project context summary (~200 words max) covering: project name, toolchain/package manager, app/package structure, test commands, and key conventions. Store as `{{project_context}}` for injection into sub-agent prompts.

5. If `story_id` was provided by the caller, use it directly. Otherwise, discover the next backlog story from sprint-status.

6. Proceed to `references/story-pipeline.md`.
