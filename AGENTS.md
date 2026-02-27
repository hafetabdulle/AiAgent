# Repository Guidelines

## Project Structure & Module Organization
This repository is currently documentation-first.
- `docs/plans/`: project plans and design documents (for example, `2026-02-27-ai-customer-service-boilerplate.md`).
- Root: repository-level guidance files (like this `AGENTS.md`).

If implementation starts (as outlined in the plan), keep this structure:
- `backend/`: FastAPI services and channel integrations.
- `dashboard/`: Next.js frontend.
- `tests/`: mirrors runtime modules (`tests/agents`, `tests/channels`, etc.).
- `infra/`: deployment and database migration assets.

## Build, Test, and Development Commands
Current repo state has no runnable app yet. Use these commands for documentation work:
- `ls docs/plans` — list available plan/design docs.
- `rg "TODO|FIXME" docs` — find open items in docs.
- `markdownlint "**/*.md"` — optional Markdown linting if installed.

When code scaffolding is added, standardize commands in a root `Makefile` or `package.json` scripts (for example, `make test`, `make dev`).

## Coding Style & Naming Conventions
For Markdown and documentation:
- Use clear, task-oriented headings (`## Overview`, `## Next Steps`).
- Keep sections short; prefer bullet lists over long paragraphs.
- File naming pattern: `YYYY-MM-DD-topic.md` in `docs/plans/`.

For future code modules, follow language defaults (PEP 8 for Python, ESLint/Prettier for TypeScript) and use descriptive, domain-based module names.

## Testing Guidelines
No automated test suite is present yet.
- For docs changes, verify links, dates, and consistency across related plan files.
- Once code is added, place tests under `tests/` with names like `test_<feature>.py` or `<feature>.spec.ts`.
- Add at least one test per new behavior and one regression test for bug fixes.

## Commit & Pull Request Guidelines
Git history is not available in this workspace yet, so adopt this convention now:
- Commit format: `type(scope): summary` (for example, `docs(plans): refine onboarding flow`).
- Keep commits focused and atomic.
- PRs should include: purpose, key changes, validation steps, and screenshots for UI changes.
- Link related issue/ticket IDs in the PR description.

## Security & Configuration Tips
- Do not commit secrets, API keys, or tenant data.
- Keep environment-specific values in `.env` files (ignored by Git) and provide sanitized `.env.example` templates.

## Workflow Orchestration
### Plan Mode Default
1. Enter plan mode for any non-trivial task (3+ steps or architectural decisions).
2. If execution goes sideways, stop and re-plan immediately.
3. Use plan mode for verification work, not just implementation.
4. Write detailed specs upfront to reduce ambiguity.

### Subagent Strategy
1. Use subagents liberally to keep the main context clean.
2. Offload research, exploration, and parallel analysis to subagents.
3. For complex problems, scale analysis with more subagents.
4. Assign one focused task per subagent.

### Self-Improvement Loop
1. After any user correction, update `tasks/lessons.md` with the pattern.
2. Add explicit rules that prevent repeating the same mistake.
3. Iterate on lessons until the mistake rate drops.
4. Review relevant lessons at the start of each session.

### Verification Before Done
1. Do not mark work complete without proof it works.
2. Diff behavior between `main` and current changes when relevant.
3. Ask: “Would a staff engineer approve this?”
4. Run tests, inspect logs, and demonstrate correctness.

### Demand Elegance (Balanced)
1. For non-trivial changes, pause and ask if there is a more elegant approach.
2. If a fix is hacky, re-implement with the cleanest solution informed by what was learned.
3. Skip over-engineering for simple, obvious fixes.
4. Challenge your own implementation before presenting it.

### Autonomous Bug Fixing
1. When given a bug report, fix it without requiring user hand-holding.
2. Anchor fixes in logs, errors, or failing tests, then resolve fully.
3. Minimize user context switching during debugging.
4. Proactively fix failing CI tests.

### Task Management
1. Plan first: write a checkable plan in `tasks/todo.md`.
2. Verify plan: check in before implementation starts.
3. Track progress: mark items complete as work progresses.
4. Explain changes: add a high-level summary at each step.
5. Document results: include a review section in `tasks/todo.md`.
6. Capture lessons: update `tasks/lessons.md` after corrections.

### Core Principles
1. Simplicity first: keep changes minimal and focused.
2. No laziness: find root causes; avoid temporary fixes.
3. Minimal impact: touch only what is necessary and avoid regressions.
