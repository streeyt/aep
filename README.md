# Autonomous Epic Pipeline (AEP)

Autonomous implementation pipeline that takes epics from backlog to done -- orchestrating story creation, implementation, multi-reviewer quality gates, optional second-opinion reviews, documentation, CI verification, and sprint tracking.

AEP discovers project context from your `CLAUDE.md` and architecture docs at runtime, so it works with **any project** without modification.

## Skills

| Skill | Command | Description |
|-------|---------|-------------|
| **aep-implement-epic** | `/aep-implement-epic <epic-ids>` | Run the full pipeline for one or more epics (e.g. `1` or `1,2,3`) |
| **aep-implement-story** | `/aep-implement-story [story-id]` | Run the 12-step story pipeline: create, implement, verify, review, fix, document, commit, quality report |
| **aep-post-story-quality** | `/aep-post-story-quality [story-id]` | Run a 7-step quality gate on a manually-implemented story |

## Installation

### Using the Vercel Skills CLI (recommended)

```bash
# Install all skills to Claude Code
npx skills add steveharman/aep --agent claude-code

# Install all skills to all supported agents
npx skills add steveharman/aep --all

# List available skills first
npx skills add steveharman/aep --list
```

### Manual installation

Copy the skill folders from `skills/` into your project's `.claude/skills/` directory:

```bash
git clone git@github.com:steveharman/aep.git /tmp/aep
cp -r /tmp/aep/skills/aep-* .claude/skills/
```

## Configuration

AEP is configured via a single `aep.config.json` file at your project root. Copy the template and edit it:

```bash
cp .claude/skills/aep-implement-story/aep.config.json ./aep.config.json
```

All settings have sensible defaults. AEP works without a config file -- it will use defaults for everything. You only need to create one if you want to change something.

### aep.config.json

```json
{
  "planning_artifacts": "_bmad-output/planning-artifacts",
  "implementation_artifacts": "_bmad-output/implementation-artifacts",
  "second_opinion_api_key": "",
  "docs_site": ""
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `planning_artifacts` | `_bmad-output/planning-artifacts` | Path to planning docs (architecture.md, epics.md). Relative to project root. |
| `implementation_artifacts` | `_bmad-output/implementation-artifacts` | Path to implementation docs (sprint-status.yaml, stories/). Relative to project root. |
| `second_opinion_api_key` | `""` | Your Deepseek API key. When set, the pipeline runs an independent second-opinion code review via Deepseek after Claude's own reviewers. Leave blank to skip second-opinion reviews. |
| `docs_site` | `""` | Path to your [Nextra](https://nextra.site) docs site content directory (e.g. `apps/docs-site/content`). When set, the pipeline generates API reference and story documentation as .mdx pages after each story. Leave blank to skip the documentation step. |

### What does each setting do?

**Second-opinion review** (`second_opinion_api_key`) -- When an API key is provided, the pipeline sends your code to Deepseek for an independent review after Claude's own reviewers have run. This catches issues that a single model might miss. Leave blank to skip second-opinion reviews entirely.

**Docs site** (`docs_site`) -- When this points to a [Nextra](https://nextra.site) content directory, the pipeline spawns a technical writer after each story that reads the implemented source code and generates full API reference pages (.mdx) -- props tables, return values, usage examples, architecture overviews -- plus index page stubs for new components. It then verifies the Nextra build passes. This builds up a wiki-style documentation site for your codebase incrementally, story by story. The directory must already exist -- AEP writes into it but does not create it. Set up your Nextra docs site first, then point `docs_site` at its content directory.

### Advanced tuning (customize.toml)

Each skill has additional tuneable parameters via `customize.toml`. Override without editing skill files by creating:

- **Team overrides:** `_bmad/custom/aep-implement-story.toml`
- **Personal overrides:** `_bmad/custom/aep-implement-story.user.toml`

| Setting | Default | Skill | Description |
|---------|---------|-------|-------------|
| `max_fix_loops` | 3 | aep-implement-story | Max fix iterations per step |
| `second_opinion_model` | `"deepseek-v4-pro"` | aep-implement-story | Model ID for second-opinion reviews |
| `docs_generate_command` | `""` | both | Command to run after writing .mdx files (e.g. a custom page generator) |
| `max_loopbacks_per_step` | 2 | aep-post-story-quality | Max rework iterations per quality step |

### Migrating from /aep-setup

If you previously used the setup wizard, create `aep.config.json` at your project root and copy your artifact paths from `_bmad/config.yaml` (the `aep` section). The old config files are no longer read by AEP and can be removed.

## Prerequisites

AEP depends on the [BMad framework](https://github.com/bmad-artifacts/bmad-agent) being installed in your project with the following modules:

| Module | Why |
|--------|-----|
| **BMad Core** | Review task templates (adversarial, edge-case) |
| **BMM** (Build, Manage, Monitor) | Stock skills: create-story, dev-story, code-review, tech-writer, agent-dev |
| **TEA** (Test Architecture Enterprise) | Test review and traceability workflows |

Additional requirements:

- **`CLAUDE.md`** at project root with your project's rules, toolchain, and conventions
- **Planning artifacts** (architecture.md, epics.md) in your configured location
- **Sprint status YAML** with story entries
- **GitHub CLI (`gh`)** for CI verification
- **Deepseek API key** (optional) for second-opinion reviews -- set `second_opinion_api_key` in `aep.config.json`
- **[Nextra](https://nextra.site)** (optional) -- required when `docs_site` is configured. The pipeline verifies Nextra is installed before running the docs step.

## How it works

### Dynamic project context

Unlike hardcoded pipelines, AEP reads your project's `CLAUDE.md` and architecture docs at runtime to understand your tech stack, conventions, and review rules. Sub-agent prompts receive this context dynamically, so the same pipeline works for a Next.js dashboard, a Go microservice, or a Python ML project.

### Story pipeline (12 steps)

1. **Create story spec** -- acceptance criteria, implementation constraints, tasks
2. **Implement** -- all tasks with tests, red-green-refactor
3. **Local verification** -- tests + type check before burning reviewer tokens
4. **Parallel review** -- 3 simultaneous reviewers (adversarial, edge-case, test quality)
5. **Batch fix** -- all HIGH/MEDIUM findings in a single pass
6. **Second-opinion review** -- optional independent review via alternative LLM
7. **Second-opinion fix** -- fix any findings from the second opinion
8. **Complementary review** -- business logic and functional review
9. **Documentation** -- API reference and story docs for your Nextra site
10. **Commit and push** -- staged commit with proper message
11. **CI verification** -- poll CI, auto-fix failures
12. **Quality report** -- consolidated report, mark story done

### Epic pipeline

Loops the story pipeline across all pending stories in one or more epics. Each story runs in a fresh `claude -p` subprocess for context isolation. Triple-signal verification (sprint status + quality report + CI) confirms completion. Idempotent -- done stories are skipped on re-run.

## License

MIT
