# TASK_QUEUE.md — ShotRecipe Actionable Task Queue

Tasks are ordered by priority and dependency. Keep statuses factual:
`TODO` | `IN_PROGRESS` | `IN_REVIEW` | `BLOCKED` | `DONE` (only after verified merge/evidence).

---

## TASK-001 — Read-only Baseline Audit of Existing Application
- **Priority:** P0 (Do first)
- **Status:** `TODO`
- **Owner:** Antigravity (implementation/inspection) → ChatGPT (review & triage)
- **Description:** Perform a thorough read-only audit of the extracted `ShotRecipe_v2_source.zip` codebase without modifying any source code or ZIP archives. Inspect `MainActivity.java`, `AccountActivity.java`, `SupabaseService.java`, `CloudConfig.java`, `AndroidManifest.xml`, `app/build.gradle`, `supabase/schema.sql`, `validate_references.py`, `tools/*`, and `reference_manifest.csv`. Identify bugs, deprecated APIs (confirming the Run #12 javac warning), security/privacy issues, hardcoded assumptions, and missing validations.
- **Acceptance Criteria:**
  - Findings documented in a PR/report (or updated `PROJECT_STATUS.md`) with exact file paths and line numbers.
  - Every confirmed bug, security risk, and discrepancy is linked to a follow-up task with proposed priority.
  - Zero edits made to `ShotRecipe_v2_source.zip`, `ShotRecipe_v0.6_source.zip`, or app source files.
  - Confirmed list of exact `makeRecipe(...)` rules, error-handling gaps, and RLS/storage alignment issues.

## TASK-002 — Add Root `.gitignore` and Propose Source-Layout Migration
- **Priority:** P0
- **Status:** `TODO`
- **Owner:** Antigravity (proposal + `.gitignore` after scope confirmed) → Owner + ChatGPT (decision)
- **Description:** Add a root `.gitignore` preventing commits of `build_src/`, `build/`, `.gradle/`, `local.properties`, `*.apk`, and temporary archives. Separately write a concise proposal weighing keeping `ShotRecipe_v2_source.zip` vs unpacking source directly into git (and whether to archive `ShotRecipe_v0.6_source.zip`).
- **Acceptance Criteria:**
  - `.gitignore` covers extracted build folders, Gradle/Android outputs, and secret/local files.
  - Written trade-off proposal covers git diffability, CI speed, repo size/history, and rollback safety.
  - No archive is deleted or unpacked onto `main` without explicit owner approval.

## TASK-003 — Reconcile Supabase Storage Bucket, Paths, Manifest & Tooling
- **Priority:** P1
- **Status:** `TODO`
- **Owner:** Antigravity → ChatGPT (review)
- **Description:** Resolve the verified mismatch across `CloudConfig.java` / `SUPABASE_SETUP.md` / `supabase/schema.sql` (`reference-images`, `masters/ref_001.jpg`), `tools/upload_to_supabase.sh` (`reference-masters`, `references/$id/$base`, Termux shebang), and `reference_manifest.csv` (`references/ref_001/master.jpg`).
- **Acceptance Criteria:**
  - One canonical bucket name and object key layout agreed upon and documented.
  - `CloudConfig.java`, `supabase/schema.sql`, `SUPABASE_SETUP.md`, `reference_manifest.csv`, `tools/prepare_reference_assets.py`, and `tools/upload_to_supabase.sh` all agree on paths and bucket name.
  - `tools/upload_to_supabase.sh` uses a portable bash shebang (`#!/usr/bin/env bash`) and passes `bash -n`.
  - No Supabase secret key is committed or referenced in Android code/CI APK builds.

## TASK-004 — Harden Favorites Sync, Auth Token Handling & Account Errors
- **Priority:** P1
- **Status:** `TODO`
- **Owner:** Antigravity → ChatGPT (security & architecture review)
- **Description:** Address verified issues from inspection: `syncFavoritesFromCloud` overwriting offline local favorites, unused `sb_refresh_token` (no token refresh), plain `SharedPreferences` token storage with `allowBackup="true"`, and basic error handling in `SupabaseService`/`AccountActivity`.
- **Acceptance Criteria:**
  - Explicit conflict-resolution rule documented and implemented (e.g., union/merge or timestamped sync) so offline favorites are not silently lost on sign-in/resume.
  - Expired access tokens refresh safely or sign the user out cleanly with clear UI messaging.
  - Token storage and backup rules reviewed (`android:allowBackup` / backup extraction rules or encrypted storage assessment using free/standard AndroidX options).
  - Unit tests cover favorite merge/conflict logic and URL/error handling.

## TASK-005 — Build Test & CI Quality Baseline
- **Priority:** P1
- **Status:** `TODO`
- **Owner:** Antigravity → ChatGPT (review)
- **Description:** Add baseline automated verification without paid tools: run `validate_references.py` in CI, add JVM unit tests (`app/src/test/`), evaluate running `:app:lintDebug`, resolve the Run #12 deprecated API warning, check `actions/upload-artifact` Node.js 24 upgrade availability, and assess adding a Gradle Wrapper (`gradlew`).
- **Acceptance Criteria:**
  - `validate_references.py` runs automatically in `.github/workflows/build.yml` on PRs and pushes to `main`.
  - At least initial JVM unit tests cover `formatShutter`, `formatEv`, `adaptLens`, `apertureFor`, and `CloudConfig` helpers.
  - Run #12 deprecated API warning is identified and fixed (e.g., migrating `onBackPressed()` if applicable).
  - `:app:assembleDebug` and test tasks pass in CI; unused nested `ShotRecipe_v2/.github/workflows/build-apk.yml` is addressed after approval.

## TASK-006 — Reference Library Quality, Rights Clearance & Category Accuracy Audit
- **Priority:** P1
- **Status:** `TODO`
- **Owner:** Owner (licensing/visual approval) + Antigravity (scripted audit) + ChatGPT (category review)
- **Description:** Audit all 120 bundled reference images (`ref_001.webp`–`ref_120.webp`): 55/120 are below 3840 px long edge (min 1920 px), all 120 are below the 1.5 MB master gate, and all 120 rows in `reference_manifest.csv` carry `REPLACE_WITH_CLEARED_LICENSE`. Track replacement plan and verify category accuracy across all 20 categories.
- **Acceptance Criteria:**
  - Per-image audit sheet lists current dimensions, byte size, category match status, and replacement/licensing status.
  - All replacement masters pass `tools/validate_reference_library.py` (`>= 3840 px`, `>= 1.5 MB`, `<= 50 MP`, unique SHA-256) with completed rights/creator/source metadata.
  - Existing assets are preserved until approved replacements are ready.

## TASK-007 — Image Loading, Caching & Deep-Zoom Reliability Audit
- **Priority:** P2
- **Status:** `TODO`
- **Owner:** Antigravity → ChatGPT (review)
- **Description:** Inspect and profile Glide thumbnail loading (`MainActivity.loadLocalImage`) and `SubsamplingScaleImageView` (`MainActivity.loadZoomReference`), including memory footprint, placeholders/error states, and design for future cloud master fallback once `reference-images` is populated.
- **Acceptance Criteria:**
  - Missing/corrupt image resources fail gracefully without blank crashes.
  - Glide override/cache settings match actual thumbnail pixel dimensions (no wasted memory or blurry scaling).
  - Feature-flagged or catalog-driven cloud-master design documented with offline-first fallback and zero 404 storms when the bucket is empty.

## TASK-008 — Improve Reference Detail Screens, Lens Comparisons & Camera Guidance
- **Priority:** P2
- **Status:** `TODO`
- **Owner:** Antigravity + ChatGPT (photography & UX review)
- **Description:** Review and improve detail-screen metadata, per-device lens comparisons (`vivo X300`, `vivo X300 Pro`, `Generic Android`), and photography-specific guidance notes instead of generic `whyText` / `adaptNote` fallbacks. Externalise recipe/device data from `MainActivity.java` where appropriate.
- **Acceptance Criteria:**
  - Each lens toggle clearly communicates focal length, aperture, and recommended trade-offs without misrepresenting the shared reference photo as a per-lens capture.
  - Recipe guidance covers lighting, composition, motion/tripod considerations, and WB rationale per recipe/category accurately.
  - Detail screen scrolls smoothly on small screens and honors font scaling.

## TASK-009 — UI Quality, Accessibility & Release-Readiness Polish
- **Priority:** P2
- **Status:** `TODO`
- **Owner:** Antigravity → ChatGPT (design/a11y review)
- **Description:** Standardise UI components, edge-to-edge system bar insets (`targetSdk 35`), contrast, touch targets (`>= 48dp`), TalkBack content descriptions, app icon (`mipmap`), and release checklist items. Also update stale internal archive docs (`README.md` still titled v0.8.1).
- **Acceptance Criteria:**
  - Key interactive controls meet `>= 48dp` touch target guidance and have meaningful content descriptions.
  - No text clipping or overlap with system bars on Android 15 (`targetSdk 35`) edge-to-edge layouts.
  - Internal archive docs align with the actual app version and architecture.

## TASK-010 — Verify Live GitHub Protection & Free-Tier Supabase Setup (Owner Checklist)
- **Priority:** P1
- **Status:** `TODO`
- **Owner:** Repository Owner (with ChatGPT/Antigravity guidance)
- **Description:** Confirm repository guardrails and free-tier cloud configuration without exposing secret values: consider enabling branch protection on `main` requiring PRs and the `Build ShotRecipe APK` check, verify `SUPABASE_PUBLISHABLE_KEY` is a publishable (not secret) key, and verify `supabase/schema.sql` RLS rules on the live free-tier project.
- **Acceptance Criteria:**
  - Branch protection status on `main` intentionally decided and documented in `PROJECT_STATUS.md`.
  - Live Supabase schema/bucket status confirmed (never paste secret keys into issues, PRs, or chat).
