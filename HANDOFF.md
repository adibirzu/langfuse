# HANDOFF: langfuse

Updated: 2026-12-14 from `main` at `f257bef7c17b489ebd79a230e906abcc2d5ef5d7`. Facts below were read from the repo and GitHub on that date; anything not found is marked unknown.

## Purpose
- 🪢 Open source agent evals & observability: Trace, evaluate, and improve LLM applications with one open platform.
- Repo: adibirzu/langfuse (public); default branch `main`.

## Done
- Latest commit on `main`: 2026-11-06 test(worker): drop duplicate silent score-batch reject (#19892)
- Recent history:
  - f257bef 2026-11-06 test(worker): drop duplicate silent score-batch reject (#19892)
  - 29d4230 2026-11-06 test(shared): drop isEnrichedBlobExportAvailable deletion guard (#19801)
  - 9b6626c 2026-11-06 fix(query-ast): bind a tuple element of a lambda parameter by value (#19885)
  - c05a1b6 2026-11-06 refactor(storage): pass a single credentials object to StorageServiceFactory (#19882)
  - 33b8eab 2026-11-06 chore(clickhouse): label id, session, time-range and project scans in query_shape (#19881)

## Next
1. unknown: no NEXT.md, STATUS.md or open PR found; the owner must state the next step here.

## Branch and PR
- Base: `main` at `f257bef7c17b489ebd79a230e906abcc2d5ef5d7`.
- Open PRs:
  - none
- Open issues (up to 10):
  - none

## Resume
Setup and test rules are in `CONTRIBUTING.md` (development setup around lines 285-298, "Running Unit Tests" around lines 409-417). Read them first: a fresh clone has no `.env` and needs the local services running (`cp .env.dev.example .env`, then `pnpm run dx` on the first run only; it resets the database and Docker containers).

```sh
git clone https://github.com/adibirzu/langfuse.git && cd langfuse
pnpm install
pnpm run lint
pnpm run typecheck
pnpm run build
```
- Tests: `pnpm run test` is listed by the repo, but per `CONTRIBUTING.md` tests run against a live instance and write and delete real data in the development database by default. Create a `.env.test` for isolation as described there before running them.
- Run the app with `pnpm run dev` after the first-run setup above.
- CI workflows: _deploy_ecs_service.yml, api-spec-preview.yml, bedrock-model-api-formats.lock.yml, build-sandbox-microvm-image.yml, ci-runtime-analyst.lock.yml, cla-assistant.yml, cla-gate.yml, claude-code-security-review.yml, claude-review-maintainer-prs.yml, clickbom.yml, codeql.yml, codespell.yml, dependabot-security-maintainer.lock.yml, deploy.yml, label-cursor-prs.yml, langfuse-skills-sync.yml, licencecheck.yml, model-price-audit.yml, nodejs-rpm.yml, openapi-export-check.yml, pipeline.yml, preview-autolabel.yml, preview-build.yml, preview-deactivate.yml, preview-health-check.yml, preview-stale-cleanup.yml, promote-main-to-production.yml, rebase-security-pr.yml, release-reminder.yml, release.yml, sdk-api-spec.yml, semgrep.yml, snyk-web.yml, snyk-worker.yml, stale_issues.yml, storybook-preview.yml, validate-pr-title.yml, warm-caches.yml, zizmor.yml.

## Do not repeat
- unknown: no record of failed attempts or already-green checks was found in the repo.

## Model or lane
- Follow fleet policy: the author and the reviewer come from different model families; Adi decides merges and deploys.
- Repo-specific model rules: see `AGENTS.md`.

## Pointers
- Status owner: unknown.
- Other state files present: `AGENTS.md`.
- Re-check with `python3 -I <path to harness-library>/tools/hl-handoff-audit.py --check --repo <path to this checkout>`.
