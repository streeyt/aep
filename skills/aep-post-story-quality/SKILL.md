---
name: aep-post-story-quality
description: 'Autonomous post-story quality gate with loop-backs. Use when the user says "run quality gate" or "quality check story".'
---

## Overview

Autonomous 7-step quality gate that runs after a story has been manually implemented. Uses Claude Code Task sub-agents for each review phase: adversarial code review, edge-case analysis, QA test generation, complementary business review, test quality assessment, traceability check, documentation, CI verification, and sprint status update. Each step supports bounded loop-backs with targeted verification (not full re-runs). Halts immediately on any step that fails after max loop-backs.

Use this when you've implemented a story manually and want to run the full quality checks before marking it done.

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

3. Resolve customization — read `customize.toml` values (`max_loopbacks_per_step`, `activation_steps_*`, `persistent_facts`). Apply overrides from `{project-root}/_bmad/custom/aep-post-story-quality.toml` and `.user.toml` if present. Docs enabled/disabled state is already loaded from `aep.config.json` in step 1.

4. **Build project context.** Read `{project-root}/CLAUDE.md` and `{planning_artifacts}/architecture.md`. Extract a compact project context summary covering: project name, toolchain, app/package structure, test commands, key conventions. Store as `{{project_context}}`.

5. Proceed to `references/quality-gate.md`.
