---
name: "loops"
description: "A collection of AI-driven automation loops covering software development, data science, content creation, product operations, learning management, and more. Use when users need to automate workflows, fix issues, generate content, analyze data, or run quality checks."
version: "2.0.0"
author: "Loops Community"
license: "MIT"
tags: ["automation", "testing", "ci", "quality", "workflow", "ai-agents", "data-science", "content-creation", "productivity"]
supported_agents: ["Claude Code", "Cursor", "Trae", "Windsurf", "Cline"]
---

# Loops - AI-Driven Automation Loop Collection

Loops is an automated workflow instruction set for AI coding assistants (such as Claude Code, Cursor, Trae, Windsurf, Cline). Through the closed-loop pattern of "execute → check → fix → repeat", it enables AI to autonomously complete various tasks until a preset goal is reached.

> This Skill provides 100 battle-tested AI automation loops covering software development, testing, CI/CD, code quality, data science, content creation, product operations, learning management, system operations, and security compliance.

---

## Table of Contents

1. [Install the Skill](#1-install-the-skill)
2. [Using in Agents](#2-using-in-agents)
3. [Quick Start](#3-quick-start)
4. [Loop Syntax](#4-loop-syntax)
5. [Full Loop Directory](#5-full-loop-directory)
6. [Scenario Quick Reference](#6-scenario-quick-reference)
7. [Best Practices](#7-best-practices)
8. [Troubleshooting](#8-troubleshooting)
9. [Create Your Own Loop](#9-create-your-own-loop)

---

## 1. Install the Skill

> **Global installation is recommended by default.** Put Loops in `~/.loops` so every project and every agent can reference it. Only install per-project when you need project isolation.
>
> The global installation method differs by agent — choose the section for your agent below.

### 1.1 Claude Code (Recommended — globally available)

Claude Code loads `SKILL.md` as a system prompt via the `--system-prompt` startup flag, making Loops available throughout the entire session. The recommended location is `~/.loops`.

**Global installation**

```bash
# 1. Clone Loops to a global location
git clone https://github.com/Her-shey/fastloops.git ~/.loops

# 2. Start Claude Code with the system prompt
claude --system-prompt ~/.loops/SKILL.md

# 3. Use any Loop
/loop test-until-green
```

**Start a temporary session for a single Loop**

```bash
claude --system-prompt ~/.loops/prompts/test-until-green.md
```

**Already running Claude Code session**

If you already started `claude` without `--system-prompt`, paste the contents of `~/.loops/SKILL.md` directly into the conversation and continue using `/loop <name>`.

```bash
cat ~/.loops/SKILL.md | pbcopy
# Paste into Claude Code
```

### 1.2 Trae IDE (Global Skill)

Trae automatically recognizes Skills in `.trae/skills/`. The global path is `~/.trae/skills/loops/`.

```bash
# 1. Ensure Loops is at ~/.loops
git clone https://github.com/Her-shey/fastloops.git ~/.loops

# 2. Copy to Trae global Skill directory
mkdir -p ~/.trae/skills/loops
cp ~/.loops/SKILL.md ~/.trae/skills/loops/
cp -r ~/.loops/prompts ~/.trae/skills/loops/
```

After installation, type in Trae's AI chat:

```
/loop test-until-green
```

or:

```
@loops /loop test-until-green
```

> Global Skill support in Trae depends on the version. If global doesn't work, use per-project installation instead.

### 1.3 Cursor (Global `.cursorrules`)

Cursor integrates via `.cursorrules`. Place it in your home directory to apply to all projects.

```bash
# Create global .cursorrules
cat > ~/.cursorrules << 'EOF'
# Loops Skill Configuration
You are an AI developer assistant proficient in using Loops. When users ask for automated testing, CI fixes, code quality checks, content creation, data analysis, learning management, or similar tasks, first look up the corresponding Loop prompt in `~/.loops/prompts/`, then execute the task following the Loop's "execute → check → fix → repeat" pattern.

Common Loops:
- Tests failing: /loop test-until-green
- Fix CI: /loop fix-ci-until-green
- Code quality: /loop lint-typecheck-fix
- PR review: /loop pr-self-review
- TDD development: /loop autoloop-tdd
- Sync docs: /loop docs-sync-after-edits
- Blog optimization: /loop blog-post-until-publish
- Data cleaning: /loop data-cleaning-loop
- Meeting notes: /loop meeting-notes-cleaner
EOF
```

> Make sure you have already run `git clone https://github.com/Her-shey/fastloops.git ~/.loops`; otherwise the `~/.loops/prompts/` path won't exist.

### 1.4 Windsurf / Cline (Per-project)

Windsurf and Cline currently load knowledge-base files per project. Copy the files into each project once:

```bash
# Ensure Loops is at ~/.loops first
git clone https://github.com/Her-shey/fastloops.git ~/.loops

# Windsurf
mkdir -p .windsurf/knowledge
cp ~/.loops/SKILL.md .windsurf/knowledge/loops.md
cp ~/.loops/prompts/*.md .windsurf/knowledge/

# Cline
mkdir -p .cline
cp ~/.loops/SKILL.md .cline/loops.md
cp ~/.loops/prompts/*.md .cline/
```

### 1.5 Per-project Installation (Optional)

If you want a project to use a standalone Loops version:

```bash
cd your-project
mkdir -p .trae/skills/loops
cp ~/.loops/SKILL.md .trae/skills/loops/
cp -r ~/.loops/prompts .trae/skills/loops/
```

> `.trae/` is local IDE config and should not be committed. Add `.trae/` to your project's `.gitignore`.

### 1.6 Install via Git Submodule (Optional)

```bash
cd your-project
git submodule add https://github.com/Her-shey/fastloops.git .trae/skills/loops
```

---

## 2. Using in Agents

### 2.1 Claude Code

Start with `--system-prompt`, or paste `~/.loops/SKILL.md` content into the conversation:

```bash
claude --system-prompt ~/.loops/SKILL.md
/loop test-until-green
```

Or use natural language after loading:

```
Run the test loop and fix failing tests
```

### 2.2 Trae

Trae auto-discovers the Skill in `~/.trae/skills/loops/`. Type in the AI chat:

```
/loop test-until-green
```

or:

```
@loops /loop test-until-green
```

### 2.3 Cursor

Cursor reads Loops configuration from the global `~/.cursorrules`. In Composer or Chat:

```
Run the test-until-green loop to fix current tests
```

### 2.4 Windsurf / Cline

Windsurf and Cline load knowledge bases per project. After copying `~/.loops` files to the project directory, type in Chat:

```
/loop test-until-green
```

### 2.5 Universal Call Format

```
/loop <loop-name> [context arguments]

Examples:
/loop test-until-green
/loop fix-ci-until-green
/loop pr-self-review
/loop data-cleaning-loop
/loop blog-post-until-publish
```

---

## 3. Quick Start

### 3.1 One-minute onboarding

1. Install this Skill into your project (see [Install the Skill](#1-install-the-skill))
2. Open your AI coding assistant
3. Enter any Loop command, for example:

```
/loop test-until-green
```

4. The AI will automatically:
   - Run the check command
   - Find failures or gaps
   - Fix the minimal root cause
   - Re-run the check
   - Repeat until the goal is reached

### 3.2 Recommended starter Loops

| New to this? | Try this first |
|---|---|
| Make tests pass | `test-until-green` |
| Clean up code | `lint-typecheck-fix` |
| Format code | `format-until-clean` |
| Review PR quality | `pr-self-review` |
| Auto-fix CI | `fix-ci-until-green` |
| Clean data | `data-cleaning-loop` |
| Polish a blog post | `blog-post-until-publish` |
| Organize meeting notes | `meeting-notes-cleaner` |

---

## 4. Loop Syntax

### 4.1 Basic syntax

```
/loop <loop-slug>
```

### 4.2 With context arguments

Some Loops accept context arguments (the agent infers them automatically):

```
/loop flaky-test-triage --suite=auth.test.ts
/loop coverage-until-threshold --threshold=85
/loop npm-audit-fix-loop --level=high
/loop generate-unit-tests --file=utils.ts
/loop blog-post-until-publish --file=draft.md
```

> Specific arguments are inferred by the agent from the Loop description. You can also specify them explicitly in your prompt.

### 4.3 Chaining Loops

Loops can be chained:

```
First run /loop lint-typecheck-fix, then run /loop test-until-green
```

---

## 5. Full Loop Directory

### Category Summary

| Category | Count | Category | Count |
|---|---|---|---|
| [Testing](#testing) | 7 | [Code Generation & Refactoring](#code-generation--refactoring) | 8 |
| [CI/CD](#cicd) | 9 | [Database & Data](#database--data) | 5 |
| [Code Quality](#code-quality) | 4 | [Frontend & UI](#frontend--ui) | 4 |
| [API / Specs](#api--specs) | 2 | [Backend & API Development](#backend--api-development) | 4 |
| [Dependency Management](#dependency-management) | 4 | [Data Science & Analytics](#data-science--analytics) | 6 |
| [Security](#security) | 1 | [Content Creation & Writing](#content-creation--writing) | 7 |
| [Development Process](#development-process) | 5 | [Product & Design](#product--design) | 4 |
| [Documentation](#documentation) | 1 | [Operations & Marketing](#operations--marketing) | 4 |
| [Performance](#performance) | 1 | [Learning & Knowledge Management](#learning--knowledge-management) | 5 |
| [Accessibility](#accessibility) | 1 | [Productivity & Efficiency](#productivity--efficiency) | 4 |
| [Pull Request](#pull-request) | 2 | [System & DevOps](#system--devops) | 5 |
| [Deployment](#deployment) | 1 | [Security & Compliance](#security--compliance) | 4 |
| [Maintenance](#maintenance) | 1 | | |
| [Git Hooks](#git-hooks) | 1 | | |

### Testing

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `test-until-green` | All tests pass | `npm test` | [prompts/test-until-green.md](prompts/test-until-green.md) |
| `e2e-until-green` | E2E test suite passes | `npm run test:e2e` | [prompts/e2e-until-green.md](prompts/e2e-until-green.md) |
| `flaky-test-triage` | Classify failures as flaky or real | `npm test -- --testPathPattern=<failing-suite>` | [prompts/flaky-test-triage.md](prompts/flaky-test-triage.md) |
| `visual-regression-until-match` | Visual regression suite passes with intentional UI only | `npx playwright test --grep @visual` | [prompts/visual-regression-until-match.md](prompts/visual-regression-until-match.md) |
| `coverage-until-threshold` | Coverage meets threshold | `npm test -- --coverage` | [prompts/coverage-until-threshold.md](prompts/coverage-until-threshold.md) |
| `staging-smoke-test` | Staging smoke tests pass | `npm run smoke:staging` | [prompts/staging-smoke-test.md](prompts/staging-smoke-test.md) |
| `post-edit-test-guard` | Related tests pass after edits | `npm test -- --findRelatedTests <files>` | [prompts/post-edit-test-guard.md](prompts/post-edit-test-guard.md) |

### CI/CD

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `ship-pr-until-green` | PR is open and all CI checks pass | `gh pr checks` | [prompts/ship-pr-until-green.md](prompts/ship-pr-until-green.md) |
| `fix-ci-until-green` | Latest CI run on current branch passes | `gh run list ...` | [prompts/fix-ci-until-green.md](prompts/fix-ci-until-green.md) |
| `ci-failure-watcher` | Latest CI run on current branch is green | `gh run list ...` | [prompts/ci-failure-watcher.md](prompts/ci-failure-watcher.md) |
| `build-until-green` | Production build succeeds | `npm run build` | [prompts/build-until-green.md](prompts/build-until-green.md) |
| `pre-commit-guard` | Block git commits when tests fail | `npm test` | [prompts/pre-commit-guard.md](prompts/pre-commit-guard.md) |
| `pr-self-review` | Three clean self-review passes on the current diff | `git diff main...HEAD` | [prompts/pr-self-review.md](prompts/pr-self-review.md) |
| `pr-babysitter` | PRs labeled codex-watch stay healthy | `gh pr list --label "codex-watch"` | [prompts/pr-babysitter.md](prompts/pr-babysitter.md) |
| `pr-watch-loop` | codex-watch PRs stay healthy and unblocked | `gh pr list --label codex-watch ...` | [prompts/pr-watch-loop.md](prompts/pr-watch-loop.md) |
| `spec-first-ship` | Every requirement in spec.md is implemented and checked off | `npm test` | [prompts/spec-first-ship.md](prompts/spec-first-ship.md) |

### Code Quality

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `lint-typecheck-fix` | Lint and typecheck are clean | `npm run lint && npx tsc --noEmit` | [prompts/lint-typecheck-fix.md](prompts/lint-typecheck-fix.md) |
| `format-until-clean` | Formatter runs clean | `npm run format` | [prompts/format-until-clean.md](prompts/format-until-clean.md) |
| `de-sloppify-pass` | Recent changes are clean and minimal | `npm run lint && npm test` | [prompts/de-sloppify-pass.md](prompts/de-sloppify-pass.md) |
| `knip-until-clean` | knip reports no unused code or dependencies | `npx knip` | [prompts/knip-until-clean.md](prompts/knip-until-clean.md) |

### API / Specs

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `api-contract-until-match` | API implementation matches published contract | `npm run test:contract` | [prompts/api-contract-until-match.md](prompts/api-contract-until-match.md) |
| `openapi-sync-until-valid` | openapi.yaml lints clean and matches implemented routes | `npx @redocly/cli lint openapi.yaml` | [prompts/openapi-sync-until-valid.md](prompts/openapi-sync-until-valid.md) |

### Dependency Management

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `dependency-upgrade-one-by-one` | Critical outdated dependencies upgraded and tests green | `npm outdated && npm test && npm run build` | [prompts/dependency-upgrade-one-by-one.md](prompts/dependency-upgrade-one-by-one.md) |
| `migration-until-applied` | All database migrations applied cleanly | `npx prisma migrate status` | [prompts/migration-until-applied.md](prompts/migration-until-applied.md) |
| `dependency-audit-weekly` | Deliver weekly dependency audit summary | `npm outdated \|\| true` | [prompts/dependency-audit-weekly.md](prompts/dependency-audit-weekly.md) |
| `npm-audit-fix-loop` | No high or critical npm audit vulnerabilities | `npm audit --audit-level=high && npm test` | [prompts/npm-audit-fix-loop.md](prompts/npm-audit-fix-loop.md) |

### Security

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `security-audit-weekly` | Deliver weekly npm audit summary and fix plan | `npm audit --json` | [prompts/security-audit-weekly.md](prompts/security-audit-weekly.md) |

### Development Process

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `autoloop-tdd` | Implement target behavior test-first | `npm test` | [prompts/autoloop-tdd.md](prompts/autoloop-tdd.md) |
| `changelog-sync-after-ship` | CHANGELOG.md has accurate [Unreleased] entry | `git log -5 --oneline` | [prompts/changelog-sync-after-ship.md](prompts/changelog-sync-after-ship.md) |
| `investigation-script-loop` | Prove root cause with a minimal reproduction script | `node scripts/investigate.mjs` | [prompts/investigation-script-loop.md](prompts/investigation-script-loop.md) |
| `ralph-story-executor` | Every story has passes: true | `npm test && npm run lint && npm run build` | [prompts/ralph-story-executor.md](prompts/ralph-story-executor.md) |
| `reflexion-debug-loop` | Failing test or reproduction passes | `npm test -- --testNamePattern=<test>` | [prompts/reflexion-debug-loop.md](prompts/reflexion-debug-loop.md) |

### Documentation

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `docs-sync-after-edits` | Docs match current code changes | `git diff main...HEAD --name-only` | [prompts/docs-sync-after-edits.md](prompts/docs-sync-after-edits.md) |

### Performance

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `bundle-size-budget` | Client bundle stays within budget | `npm run build && npm run size-limit` | [prompts/bundle-size-budget.md](prompts/bundle-size-budget.md) |

### Accessibility

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `a11y-audit-until-clean` | No critical accessibility violations on changed UI | `npm run test:a11y` | [prompts/a11y-audit-until-clean.md](prompts/a11y-audit-until-clean.md) |

### Pull Request

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `merge-conflict-resolver` | Branch rebases onto main successfully and tests pass | `npm test` | [prompts/merge-conflict-resolver.md](prompts/merge-conflict-resolver.md) |
| `post-merge-regression-guard` | Smoke tests pass immediately after each merge or rebase | `npm run test:smoke` | [prompts/post-merge-regression-guard.md](prompts/post-merge-regression-guard.md) |

### Deployment

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `deploy-verification-loop` | All post-deploy health and smoke endpoints return success | `curl -fsS <your-health-url>` | [prompts/deploy-verification-loop.md](prompts/deploy-verification-loop.md) |

### Maintenance

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `independent-verifier-pass` | Build, lint, and tests pass under independent verification | `npm run build && npm run lint && npm test` | [prompts/independent-verifier-pass.md](prompts/independent-verifier-pass.md) |

### Git Hooks

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `guardrails-learning-loop` | Tests and lint pass without repeating prior failure patterns | `npm test && npm run lint` | [prompts/guardrails-learning-loop.md](prompts/guardrails-learning-loop.md) |

### Code Generation & Refactoring

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `code-review-until-clean` | Code passes structured review checklist | `python scripts/review_checklist.py` | [prompts/code-review-until-clean.md](prompts/code-review-until-clean.md) |
| `refactor-until-clean` | Target module meets clean code standards | `npm run lint && npm test` | [prompts/refactor-until-clean.md](prompts/refactor-until-clean.md) |
| `generate-unit-tests` | Target function has passing unit tests for edge cases | `npm test -- <target-file>` | [prompts/generate-unit-tests.md](prompts/generate-unit-tests.md) |
| `component-scaffold-loop` | New UI component has tests and stories generated | `npm test -- <component-name>` | [prompts/component-scaffold-loop.md](prompts/component-scaffold-loop.md) |
| `api-endpoint-generator` | New API endpoint has handler, route, and tests implemented | `npm run test:api` | [prompts/api-endpoint-generator.md](prompts/api-endpoint-generator.md) |
| `error-handling-audit` | All public functions have consistent error handling | `npm run lint && npm test` | [prompts/error-handling-audit.md](prompts/error-handling-audit.md) |
| `type-definition-sync` | TypeScript types match runtime API and database schema | `npx tsc --noEmit` | [prompts/type-definition-sync.md](prompts/type-definition-sync.md) |
| `dead-code-removal` | No unused exports, variables, or functions remain | `npx knip --no-exit-code && npm test` | [prompts/dead-code-removal.md](prompts/dead-code-removal.md) |

### Database & Data

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `schema-migration-loop` | Database schema changes are migrated and tests pass | `npx prisma migrate dev && npm test` | [prompts/schema-migration-loop.md](prompts/schema-migration-loop.md) |
| `query-performance-loop` | Slow queries optimized below threshold | `npm run benchmark:queries` | [prompts/query-performance-loop.md](prompts/query-performance-loop.md) |
| `seed-data-validator` | Seed data loads cleanly with valid references | `npm run db:seed && npm run test:seed` | [prompts/seed-data-validator.md](prompts/seed-data-validator.md) |
| `backup-verify-loop` | Latest database backup restores successfully | `npm run db:backup:verify` | [prompts/backup-verify-loop.md](prompts/backup-verify-loop.md) |
| `data-consistency-check` | No orphaned records or constraint violations | `npm run db:consistency` | [prompts/data-consistency-check.md](prompts/data-consistency-check.md) |

### Frontend & UI

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `responsive-until-match` | UI renders correctly at all target breakpoints | `npx playwright test --grep @responsive` | [prompts/responsive-until-match.md](prompts/responsive-until-match.md) |
| `design-token-sync` | All UI uses approved design tokens | `npm run lint:design-tokens` | [prompts/design-token-sync.md](prompts/design-token-sync.md) |
| `component-library-update` | Component library updated with new variants and docs | `npm run storybook:build` | [prompts/component-library-update.md](prompts/component-library-update.md) |
| `frontend-error-boundary-check` | All routes have error boundaries and fallback UI | `npm run lint:error-boundaries` | [prompts/frontend-error-boundary-check.md](prompts/frontend-error-boundary-check.md) |

### Backend & API Development

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `rate-limit-enforcer` | All public endpoints enforce rate limiting | `npm run test:rate-limit` | [prompts/rate-limit-enforcer.md](prompts/rate-limit-enforcer.md) |
| `authz-policy-loop` | All sensitive endpoints enforce authorization | `npm run test:authz` | [prompts/authz-policy-loop.md](prompts/authz-policy-loop.md) |
| `api-validation-loop` | All API inputs are validated and sanitized | `npm run test:api-validation` | [prompts/api-validation-loop.md](prompts/api-validation-loop.md) |
| `logging-audit-loop` | All critical paths produce structured logs | `npm run lint:logging` | [prompts/logging-audit-loop.md](prompts/logging-audit-loop.md) |

### Data Science & Analytics

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `data-cleaning-loop` | Dataset passes quality checks | `python scripts/data_quality.py` | [prompts/data-cleaning-loop.md](prompts/data-cleaning-loop.md) |
| `model-training-loop` | Model reaches target accuracy on validation set | `python scripts/train.py --validate` | [prompts/model-training-loop.md](prompts/model-training-loop.md) |
| `feature-engineering-loop` | Feature set improves model performance | `python scripts/evaluate_features.py` | [prompts/feature-engineering-loop.md](prompts/feature-engineering-loop.md) |
| `data-pipeline-until-green` | Data pipeline runs end-to-end without errors | `python scripts/run_pipeline.py` | [prompts/data-pipeline-until-green.md](prompts/data-pipeline-until-green.md) |
| `experiment-tracker` | Experiment results are logged and reproducible | `python scripts/check_experiments.py` | [prompts/experiment-tracker.md](prompts/experiment-tracker.md) |
| `dashboard-sync-loop` | Dashboard reflects the latest data and metrics | `python scripts/refresh_dashboard.py` | [prompts/dashboard-sync-loop.md](prompts/dashboard-sync-loop.md) |

### Content Creation & Writing

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `blog-post-until-publish` | Blog post is polished and ready to publish | `python scripts/blog_quality.py draft.md` | [prompts/blog-post-until-publish.md](prompts/blog-post-until-publish.md) |
| `readme-improvement-loop` | README is clear, complete, and follows best practices | `python scripts/readme_lint.py` | [prompts/readme-improvement-loop.md](prompts/readme-improvement-loop.md) |
| `social-post-generator` | Social media posts generated for each platform | `python scripts/check_posts.py` | [prompts/social-post-generator.md](prompts/social-post-generator.md) |
| `newsletter-until-send` | Newsletter passes review and all links are valid | `python scripts/newsletter_check.py` | [prompts/newsletter-until-send.md](prompts/newsletter-until-send.md) |
| `video-script-loop` | Video script meets target length and clarity | `python scripts/script_review.py` | [prompts/video-script-loop.md](prompts/video-script-loop.md) |
| `translation-review-loop` | Translation is accurate and natural | `python scripts/translation_check.py` | [prompts/translation-review-loop.md](prompts/translation-review-loop.md) |
| `ad-copy-optimizer` | Ad copy variants pass conversion checklist | `python scripts/ad_copy_check.py` | [prompts/ad-copy-optimizer.md](prompts/ad-copy-optimizer.md) |

### Product & Design

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `prd-review-loop` | PRD is complete, clear, and ready for development | `python scripts/prd_check.py` | [prompts/prd-review-loop.md](prompts/prd-review-loop.md) |
| `user-story-generator` | User stories generated for each feature | `python scripts/story_check.py` | [prompts/user-story-generator.md](prompts/user-story-generator.md) |
| `design-review-loop` | Design follows system specs and accessibility rules | `python scripts/design_check.py` | [prompts/design-review-loop.md](prompts/design-review-loop.md) |
| `competitive-analysis-loop` | Competitive analysis report is complete with sources | `python scripts/competitor_check.py` | [prompts/competitive-analysis-loop.md](prompts/competitive-analysis-loop.md) |

### Operations & Marketing

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `seo-audit-loop` | Pages pass SEO checklist | `python scripts/seo_check.py` | [prompts/seo-audit-loop.md](prompts/seo-audit-loop.md) |
| `email-campaign-loop` | Email campaign reviewed and all links valid | `python scripts/email_check.py` | [prompts/email-campaign-loop.md](prompts/email-campaign-loop.md) |
| `analytics-health-check` | All critical events tracked correctly | `python scripts/analytics_check.py` | [prompts/analytics-health-check.md](prompts/analytics-health-check.md) |
| `release-notes-generator` | Release notes generated and reviewed | `python scripts/release_notes_check.py` | [prompts/release-notes-generator.md](prompts/release-notes-generator.md) |

### Learning & Knowledge Management

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `flashcard-generator` | Flashcards generated for key concepts | `python scripts/flashcard_check.py` | [prompts/flashcard-generator.md](prompts/flashcard-generator.md) |
| `study-plan-optimizer` | Study plan is realistic and covers all topics | `python scripts/study_plan_check.py` | [prompts/study-plan-optimizer.md](prompts/study-plan-optimizer.md) |
| `note-organizer` | Notes are tagged, linked, and well-structured | `python scripts/note_check.py` | [prompts/note-organizer.md](prompts/note-organizer.md) |
| `research-synthesis-loop` | Research summarizes sources and key insights | `python scripts/research_check.py` | [prompts/research-synthesis-loop.md](prompts/research-synthesis-loop.md) |
| `quiz-validator` | Quiz questions are accurate with correct answers | `python scripts/quiz_check.py` | [prompts/quiz-validator.md](prompts/quiz-validator.md) |

### Productivity & Efficiency

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `meeting-notes-cleaner` | Meeting notes are structured with action items | `python scripts/meeting_check.py` | [prompts/meeting-notes-cleaner.md](prompts/meeting-notes-cleaner.md) |
| `inbox-zero-loop` | Inbox has no unread actionable emails | `python scripts/inbox_check.py` | [prompts/inbox-zero-loop.md](prompts/inbox-zero-loop.md) |
| `task-prioritizer` | Tasks ranked by impact and effort | `python scripts/task_check.py` | [prompts/task-prioritizer.md](prompts/task-prioritizer.md) |
| `weekly-review-loop` | Weekly review report completed | `python scripts/weekly_review_check.py` | [prompts/weekly-review-loop.md](prompts/weekly-review-loop.md) |

### System & DevOps

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `docker-build-until-green` | Docker image builds and passes health check | `docker build -t app . && docker run --rm app healthcheck` | [prompts/docker-build-until-green.md](prompts/docker-build-until-green.md) |
| `terraform-plan-until-clean` | terraform plan shows no unexpected changes | `terraform plan -detailed-exitcode` | [prompts/terraform-plan-until-clean.md](prompts/terraform-plan-until-clean.md) |
| `log-anomaly-detector` | Recent logs have no critical anomalies | `python scripts/log_anomaly.py` | [prompts/log-anomaly-detector.md](prompts/log-anomaly-detector.md) |
| `ssl-certificate-monitor` | All domains have valid SSL certificates | `python scripts/ssl_check.py` | [prompts/ssl-certificate-monitor.md](prompts/ssl-certificate-monitor.md) |
| `backup-routine-loop` | All critical data is backed up and verified | `python scripts/backup_check.py` | [prompts/backup-routine-loop.md](prompts/backup-routine-loop.md) |

### Security & Compliance

| Loop | Goal | Check Command | Prompt |
|---|---|---|---|
| `secret-scan-loop` | No secrets or credentials in the repository | `npx secretlint --maskSecrets "**/*"` | [prompts/secret-scan-loop.md](prompts/secret-scan-loop.md) |
| `compliance-checklist-loop` | All compliance checklist items are satisfied | `python scripts/compliance_check.py` | [prompts/compliance-checklist-loop.md](prompts/compliance-checklist-loop.md) |
| `privacy-policy-audit` | Privacy policy matches current data practices | `python scripts/privacy_check.py` | [prompts/privacy-policy-audit.md](prompts/privacy-policy-audit.md) |
| `access-review-loop` | All user access permissions are justified | `python scripts/access_review.py` | [prompts/access-review-loop.md](prompts/access-review-loop.md) |

---

## 6. Scenario Quick Reference

### Software Development

| What you want to do | Loop | Example |
|---|---|---|
| Make all tests green | `test-until-green` | `/loop test-until-green` |
| Fix CI failures | `fix-ci-until-green` | `/loop fix-ci-until-green` |
| Auto lint fix | `lint-typecheck-fix` | `/loop lint-typecheck-fix` |
| Auto format | `format-until-clean` | `/loop format-until-clean` |
| Review your own PR | `pr-self-review` | `/loop pr-self-review` |
| Upgrade dependencies | `dependency-upgrade-one-by-one` | `/loop dependency-upgrade-one-by-one` |
| Fix security vulnerabilities | `npm-audit-fix-loop` | `/loop npm-audit-fix-loop` |
| TDD development | `autoloop-tdd` | `/loop autoloop-tdd` |
| Sync docs | `docs-sync-after-edits` | `/loop docs-sync-after-edits` |
| Resolve merge conflicts | `merge-conflict-resolver` | `/loop merge-conflict-resolver` |
| Verify deployment | `deploy-verification-loop` | `/loop deploy-verification-loop` |
| Optimize performance | `bundle-size-budget` | `/loop bundle-size-budget` |
| Refactor code | `refactor-until-clean` | `/loop refactor-until-clean` |
| Generate unit tests | `generate-unit-tests` | `/loop generate-unit-tests` |
| Audit error handling | `error-handling-audit` | `/loop error-handling-audit` |

### Data & AI

| What you want to do | Loop | Example |
|---|---|---|
| Clean a dataset | `data-cleaning-loop` | `/loop data-cleaning-loop` |
| Train a model | `model-training-loop` | `/loop model-training-loop` |
| Feature engineering | `feature-engineering-loop` | `/loop feature-engineering-loop` |
| Run data pipeline | `data-pipeline-until-green` | `/loop data-pipeline-until-green` |
| Track experiments | `experiment-tracker` | `/loop experiment-tracker` |
| Refresh dashboard | `dashboard-sync-loop` | `/loop dashboard-sync-loop` |
| Database migration | `schema-migration-loop` | `/loop schema-migration-loop` |
| Optimize slow queries | `query-performance-loop` | `/loop query-performance-loop` |

### Content Creation

| What you want to do | Loop | Example |
|---|---|---|
| Polish a blog post | `blog-post-until-publish` | `/loop blog-post-until-publish` |
| Improve README | `readme-improvement-loop` | `/loop readme-improvement-loop` |
| Generate social posts | `social-post-generator` | `/loop social-post-generator` |
| Prepare newsletter | `newsletter-until-send` | `/loop newsletter-until-send` |
| Polish video script | `video-script-loop` | `/loop video-script-loop` |
| Review translation | `translation-review-loop` | `/loop translation-review-loop` |
| Optimize ad copy | `ad-copy-optimizer` | `/loop ad-copy-optimizer` |

### Product & Operations

| What you want to do | Loop | Example |
|---|---|---|
| Review PRD | `prd-review-loop` | `/loop prd-review-loop` |
| Generate user stories | `user-story-generator` | `/loop user-story-generator` |
| Design review | `design-review-loop` | `/loop design-review-loop` |
| Competitive analysis | `competitive-analysis-loop` | `/loop competitive-analysis-loop` |
| SEO audit | `seo-audit-loop` | `/loop seo-audit-loop` |
| Email campaign check | `email-campaign-loop` | `/loop email-campaign-loop` |
| Generate release notes | `release-notes-generator` | `/loop release-notes-generator` |

### Learning & Productivity

| What you want to do | Loop | Example |
|---|---|---|
| Generate flashcards | `flashcard-generator` | `/loop flashcard-generator` |
| Optimize study plan | `study-plan-optimizer` | `/loop study-plan-optimizer` |
| Organize notes | `note-organizer` | `/loop note-organizer` |
| Synthesize research | `research-synthesis-loop` | `/loop research-synthesis-loop` |
| Clean up meeting notes | `meeting-notes-cleaner` | `/loop meeting-notes-cleaner` |
| Inbox zero | `inbox-zero-loop` | `/loop inbox-zero-loop` |
| Prioritize tasks | `task-prioritizer` | `/loop task-prioritizer` |
| Weekly review | `weekly-review-loop` | `/loop weekly-review-loop` |

### System & Security

| What you want to do | Loop | Example |
|---|---|---|
| Build Docker image | `docker-build-until-green` | `/loop docker-build-until-green` |
| Check Terraform | `terraform-plan-until-clean` | `/loop terraform-plan-until-clean` |
| Detect log anomalies | `log-anomaly-detector` | `/loop log-anomaly-detector` |
| Monitor SSL certs | `ssl-certificate-monitor` | `/loop ssl-certificate-monitor` |
| Scan for leaked secrets | `secret-scan-loop` | `/loop secret-scan-loop` |
| Compliance check | `compliance-checklist-loop` | `/loop compliance-checklist-loop` |
| Review access permissions | `access-review-loop` | `/loop access-review-loop` |

---

## 7. Best Practices

### 7.1 Before Running a Loop

1. **Keep the repo clean**: Commit current work before running a Loop to avoid accidental overwrites.
2. **Check environment dependencies**: Ensure the tools required by the check command are installed.
3. **Set a reasonable max iteration count**: Avoid infinite loops.
4. **Back up important data**: For content creation and data processing Loops, back up originals first.

### 7.2 Loop Execution Principles

- **Minimal diff**: Fix only the minimal root cause each iteration.
- **Never skip checks**: Always run the check command after each change.
- **Preserve evidence**: Consider screenshotting or saving logs for important Loop runs.
- **Human fallback**: If the max iteration count is reached without success, human intervention is required.

### 7.3 Security Recommendations

- Back up `package-lock.json` before running `npm-audit-fix-loop`, `dependency-upgrade-one-by-one`, or similar Loops.
- Loops that modify the remote repository (e.g. `fix-ci-until-green`, `ship-pr-until-green`) — confirm intent before using.
- Run production deployment Loops (e.g. `deploy-verification-loop`) under active monitoring.
- Loops involving secret scanning and access review should be audited before execution.
- Content creation Loops may generate large volumes of content — test on a small scope first.

### 7.4 Git Workflow Integration

```bash
# 1. Create a new branch
git checkout -b feature/new-stuff

# 2. Have AI implement the feature using a Loop
/loop autoloop-tdd

# 3. Self-review with a Loop
/loop pr-self-review

# 4. Commit and push
git commit -am "feat: add new stuff"
git push origin feature/new-stuff

# 5. Ensure CI passes
/loop fix-ci-until-green
```

---

## 8. Troubleshooting

### 8.1 Agent Does Not Recognize Loop Commands

**Symptom**: Entering `/loop test-until-green` does not trigger Loop execution.

**Fix**:
1. Confirm the Skill is correctly installed in the project directory.
2. Claude Code users: confirm you started with `claude --system-prompt ~/.loops/SKILL.md`, or have pasted the SKILL.md content into the conversation.
3. Describe the intent in natural language: "Please run tests and fix failures using the test-until-green pattern."

### 8.2 Check Command Not Found

**Symptom**: Loop reports `command not found` at runtime.

**Fix**:
1. Check whether the corresponding script exists in the project's `package.json`.
2. Install missing dependencies or tools.
3. Update the check command in the Loop prompt to match your project.

### 8.3 Loop Stuck in Infinite Loop

**Symptom**: The same error keeps appearing and cannot be fixed.

**Fix**:
1. Check whether the max iteration count has been reached.
2. Review the failure log from `reflexion-debug-loop`.
3. Intervene manually — the issue may require a refactor or points to a deeper problem.

---

## 9. Create Your Own Loop

### 9.1 Loop File Template

Copy `prompts/test-until-green.md` and modify it:

```markdown
---
name: "my-custom-loop"
description: "Your Loop goal"
---

# Your Loop Title

**Category:** Custom
**Slug:** `my-custom-loop`
**Max Iterations:** 5

## Goal

Describe the final state the Loop should achieve.

## Check Command

\`\`\`bash
npm run your-check-command
\`\`\`

## Exit Condition

Check command returns success.

## Steps

Step 1: Run the check command.
Step 2: If it fails, fix the minimal root cause.
Step 3: Repeat until the exit condition is met.

## Recommended Agents

Claude Code, Cursor, Trae
```

### 9.2 Principles for Creating a Loop

1. **Clear goal**: The Loop must have a verifiable objective.
2. **Explicit check command**: There must be a command that can determine whether the goal is met.
3. **Iteratively fixable**: Each failure should allow a small, incremental fix.
4. **Has an exit condition**: Prevents infinite loops.
5. **Stay minimal**: Each Loop owns exactly one responsibility.

### 9.3 Contributing a Loop

To contribute a new Loop:

1. Add a Markdown file to `prompts/`.
2. Use lowercase kebab-case for the filename, e.g. `my-new-loop.md`.
3. Update the Loop directory in `SKILL.md` and `README.md`.
4. Submit a Pull Request.

---

**License:** MIT
**Version:** 2.0.0
**Maintained by:** Loops Community
