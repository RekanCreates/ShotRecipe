# AGENTS.md — ShotRecipe Collaboration Guide

This repository uses GitHub as the shared source of truth between **Antigravity** and **ChatGPT** under a **free-first** workflow (no paid APIs, paid services, or additional subscriptions without explicit owner approval).

## Core Principles

1. **Inspect before changing:** Both agents must inspect the actual repository files, build workflow, and relevant contents of `ShotRecipe_v2_source.zip` before planning or implementing any change. Never assume planned features are already implemented.
2. **No ground-up rewrites:** Never rewrite the project from scratch without explicit approval from the repository owner.
3. **Preserve existing functionality and assets:** Never remove existing features, recipes, image assets (`ref_001.webp`–`ref_120.webp`), manifest entries, or user data without a clear reason and explicit approval.
4. **Protect secrets and credentials:** Never commit, log, hardcode, or expose API keys, Supabase secret/service-role keys, signing keys, tokens, or credentials. Client builds may only receive `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` via build-time environment variables/secrets; Row Level Security (RLS) must protect user data.
5. **Keep changes focused:** Make small, cohesive, reviewable changes that preserve compatibility with the existing Android application (`com.shotrecipe.app`, Java 17, `minSdk 26`, `targetSdk 35`, offline-first fallback).
6. **Branch and pull request workflow:** Never work directly on `main`. Always create a focused feature/automation branch, commit clean changes, and open a pull request targeting `main`.
7. **No automatic merges:** Neither agent may merge a pull request into `main` automatically. The repository owner reviews and decides when to merge.
8. **Evidence over claims:** Distinguish verified facts from assumptions or items needing investigation. Never mark roadmap items or tasks complete without verification.

## Agent Responsibilities

### Antigravity (Implementation Agent)
- Inspect the existing repository, build workflow, and source archive before editing.
- Implement approved, scoped changes on a dedicated branch.
- Run available checks (YAML validation, asset validators, Gradle builds, and automated tests when added).
- Prepare pull requests (draft PRs when incomplete, infrastructure-only, or awaiting owner review) with:
  - concise summary of changes,
  - list of changed files,
  - checks actually executed and their results,
  - items that could not be verified.
- Keep `PROJECT_STATUS.md` and `TASK_QUEUE.md` updated strictly with verified facts.

### ChatGPT (Review & Planning Agent)
- Review pull requests, diffs, architecture decisions, and proposed migrations.
- Check for bugs, regressions, security issues (especially auth, token handling, Supabase RLS, and secret exposure), and performance risks.
- Verify that documentation matches actual code and CI behavior.
- Help prioritise `ROADMAP.md` and refine acceptance criteria in `TASK_QUEUE.md`.
- Flag when a change touches binary archives (`ShotRecipe_v2_source.zip`) where line-by-line review is limited, and request extracted diffs or verification evidence when needed.

## Shared Workflow

1. Read `AGENTS.md`, `PROJECT_STATUS.md`, `ROADMAP.md`, and `TASK_QUEUE.md` before starting a task.
2. Pick one actionable task from `TASK_QUEUE.md` (or confirm scope with the owner).
3. Create a branch from `main` using a descriptive prefix (`audit/`, `automation/`, `fix/`, `feat/`, `docs/`, `chore/`).
4. Extract archives only into a temporary location outside the repository (or an ignored directory) so extracted files and build artifacts are never committed.
5. Do not modify `ShotRecipe_v0.6_source.zip` (legacy archive) unless explicitly instructed.
6. Keep `ShotRecipe_v2_source.zip` untouched during docs/CI-only tasks. For code changes while the ZIP workflow remains active, keep modifications minimal and document exactly which internal files changed.
7. Run all relevant checks and confirm `git status` contains no `build_src/`, `build/`, `.gradle/`, `local.properties`, or APK outputs.
8. Open a pull request against `main` and wait for review and CI checks before the owner merges.

## Repository-Specific Rules

- **Primary source archive:** `ShotRecipe_v2_source.zip` (built by `.github/workflows/build.yml`).
- **Legacy archive:** `ShotRecipe_v0.6_source.zip` (retained for reference; do not delete or overwrite without approval).
- **Secrets in CI:** Use only GitHub Actions secrets `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`. Never use `pull_request_target` with untrusted code, and never add a Supabase secret/service-role key to Android builds.
- **Free-first tooling:** Prefer GitHub Actions free tier, local/open-source validation tools, and Supabase free-tier capabilities unless the owner explicitly approves otherwise.
- **Workflow discipline:** Do not upgrade Java, Android SDK, Gradle, AGP, or GitHub Actions major versions unless inspection shows a concrete issue and the change is verified in CI.

## Pull Request Checklist

- [ ] Targets `main` from a separate branch (not merged automatically).
- [ ] Scope is focused on one task; no unrelated edits or unapproved rewrites.
- [ ] Existing features, assets, and legacy archives are preserved.
- [ ] No secrets, tokens, `build_src/`, or generated APKs are committed.
- [ ] Relevant verification steps and any unverified limitations are recorded clearly.
- [ ] `PROJECT_STATUS.md`, `ROADMAP.md`, and `TASK_QUEUE.md` reflect verified reality only.
