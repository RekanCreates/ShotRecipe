# TASK_QUEUE.md — ShotRecipe Actionable Task Queue

Tasks are ordered by priority and dependency. Keep statuses factual:
`TODO` | `IN_PROGRESS` | `IN_REVIEW` | `BLOCKED` | `DONE` (only after verified merge/evidence).

---

## TASK-001 — Read-only Baseline Audit of Existing Application
- **Priority:** P0 (Do first)
- **Status:** `IN_REVIEW` (report completed in `AUDIT_REPORT_TASK-001.md`; awaits ChatGPT/owner review and merge)
- **Owner:** Antigravity (implementation/inspection) → ChatGPT (review & triage)
- **Description:** Perform a thorough read-only audit of the extracted `ShotRecipe_v2_source.zip` codebase without modifying any source code or ZIP archives. Inspect `MainActivity.java`, `AccountActivity.java`, `SupabaseService.java`, `CloudConfig.java`, `AndroidManifest.xml`, `app/build.gradle`, `supabase/schema.sql`, `validate_references.py`, `tools/*`, and `reference_manifest.csv`. Identify bugs, deprecated APIs (confirming the Run #12 javac warning), security/privacy issues, hardcoded assumptions, and missing validations.
- **Acceptance Criteria:**
  - Findings documented in `AUDIT_REPORT_TASK-001.md` with exact file paths, line numbers, severity, evidence, and recommended fixes (**completed**, 39 findings: 1 Critical, 9 High, 21 Medium, 8 Low).
  - Every confirmed bug, security risk, and discrepancy is linked to a follow-up task with proposed priority (`AUD-001`–`AUD-039`).
  - Zero edits made to `ShotRecipe_v2_source.zip`, `ShotRecipe_v0.6_source.zip`, or app source files (**verified**).
  - Confirmed `makeRecipe(...)` rules, error-handling gaps, perceptual duplicate imagery, and RLS/storage alignment issues (**completed**).

## TASK-002 — Add Root `.gitignore` and Propose Source-Layout Migration
- **Priority:** P0
- **Status:** `TODO`
- **Owner:** Antigravity (proposal + `.gitignore` after scope confirmed) → Owner + ChatGPT (decision)
- **Linked Audit Findings:** `AUD-038`
- **Description:** Add a root `.gitignore` preventing commits of `build_src/`, `build/`, `.gradle/`, `local.properties`, `*.apk`, and temporary archives. Separately write a concise proposal weighing keeping `ShotRecipe_v2_source.zip` vs unpacking source directly into git (and whether to archive `ShotRecipe_v0.6_source.zip`).
- **Acceptance Criteria:**
  - `.gitignore` covers extracted build folders, Gradle/Android outputs, and secret/local files.
  - Written trade-off proposal covers git diffability, CI speed, repo size/history, and rollback safety.
  - No archive is deleted or unpacked onto `main` without explicit owner approval.

## TASK-003 — Reconcile Supabase Storage Bucket, Paths, Manifest & Tooling
- **Priority:** P1
- **Status:** `TODO`
- **Owner:** Antigravity → ChatGPT (review)
- **Linked Audit Findings:** `AUD-008`, `AUD-020`, `AUD-026`
- **Description:** Resolve the verified mismatch across `CloudConfig.java` / `SUPABASE_SETUP.md` / `supabase/schema.sql` (`reference-images`, `masters/ref_001.jpg`), `tools/upload_to_supabase.sh` (`reference-masters`, `references/$id/$base`, Termux shebang, `application/octet-stream` MIME type, `?upsert=true`), and `reference_manifest.csv` (`references/ref_001/master.jpg`). Also harden `supabase/schema.sql` (`profiles` redundant policy, `set_updated_at` `search_path`, Storage policy versioning) and `tools/prepare_reference_assets.py` (`ImageOps.exif_transpose`, ICC profile, `.heic` alignment).
- **Acceptance Criteria:**
  - One canonical bucket name and object key layout agreed upon and documented.
  - `CloudConfig.java`, `supabase/schema.sql`, `SUPABASE_SETUP.md`, `reference_manifest.csv`, `tools/prepare_reference_assets.py`, and `tools/upload_to_supabase.sh` all agree on paths and bucket name.
  - `tools/upload_to_supabase.sh` uses `#!/usr/bin/env bash`, sets proper image `Content-Type`, uses `x-upsert: true`, and passes `bash -n`.
  - No Supabase secret key is committed or referenced in Android code/CI APK builds.

## TASK-004 — Harden Favorites Sync, Auth Token Handling & Account Errors
- **Priority:** P1
- **Status:** `TODO`
- **Owner:** Antigravity → ChatGPT (security & architecture review)
- **Linked Audit Findings:** `AUD-004`, `AUD-005`, `AUD-006`, `AUD-007`, `AUD-012`, `AUD-015`, `AUD-016`, `AUD-018`, `AUD-019`, `AUD-021`
- **Description:** Address confirmed auth/sync/security bugs: `syncFavoritesFromCloud` overwriting offline local favorites + thread-safety races + reset on logout; plaintext tokens in `SharedPreferences` with `allowBackup="true"`; unused `sb_refresh_token` / expiry checks; `getErrorStream()` NPE risk, unclosed `BufferedReader`, `disconnect()` cleanup, `https://` enforcement, trailing-slash normalization, URL encoding, `Prefer: resolution=merge-duplicates` (409 handling); `AccountActivity` double-submit race, `isFinishing()` guard, email format validation, server-side logout, friendly error text, and `MainActivity` home account card refresh.
- **Acceptance Criteria:**
  - Explicit conflict-resolution rule documented and implemented so offline favorites are not silently lost on sign-in/resume, with `volatile`/generation guards and logout reset.
  - Expired access tokens refresh safely via `refresh_token` or sign the user out cleanly with clear UI messaging.
  - Auth prefs excluded from backups (`dataExtractionRules` / `fullBackupContent` or `allowBackup="false"`) and encrypted storage approach decided using free/standard AndroidX options.
  - HTTP client handles null error streams, closes streams in `try`-with-resources, disconnects in `finally`, validates `https://`, normalizes trailing `/`, and URL-encodes query parameters.
  - Unit tests cover favorite merge/conflict logic, email validation, and URL/error handling.

## TASK-005 — Build Test & CI Quality Baseline
- **Priority:** P1
- **Status:** `TODO`
- **Owner:** Antigravity → ChatGPT (review)
- **Linked Audit Findings:** `AUD-022`, `AUD-023`, `AUD-027`, `AUD-034`, `AUD-036`, `AUD-037`, `AUD-039`
- **Description:** Add baseline automated verification without paid tools: run expanded `validate_references.py` (decode check, orphan check, perceptual `dHash`) in CI, add JVM unit tests (`app/src/test/`), evaluate `:app:lintDebug`, enable `-Xlint:deprecation` and fix deprecated API warnings (`onBackPressed()`, obsolete `ListView` cache toggles), escape `buildConfigField` values properly in `app/build.gradle`, check `actions/upload-artifact` Node.js 24 upgrade availability, remove stale nested `ShotRecipe_v2/.github/workflows/build-apk.yml` after approval, and assess adding a Gradle Wrapper (`gradlew`).
- **Acceptance Criteria:**
  - `validate_references.py` runs automatically in `.github/workflows/build.yml` on PRs and pushes to `main`.
  - JVM unit tests cover `formatShutter`, `formatEv`, `adaptShutter`, `adaptLens`, `apertureFor`, `whyText`, and `CloudConfig` helpers.
  - All javac deprecation warnings are explicitly identified and resolved.
  - `:app:assembleDebug` and test tasks pass in CI; stale nested workflow removed after owner approval.

## TASK-006 — Reference Library Quality, Rights Clearance & Category Accuracy Audit
- **Priority:** P1
- **Status:** `TODO`
- **Owner:** Owner (licensing/visual approval) + Antigravity (scripted audit) + ChatGPT (category review)
- **Linked Audit Findings:** `AUD-002`, `AUD-025`, `AUD-026`, `AUD-027`
- **Description:** **Critical finding from `TASK-001`:** `reference_manifest.csv` reuses 30 `source_seed` values across 81 rows (only 69 unique seeds), and perceptual hashing (`dHash <= 6`) found 65 near-duplicate pairs (~75 visually unique clusters/120). Visual inspection confirmed `ref_116`/`ref_119` (same B&W street portrait used for "Architecture B&W") and `ref_054`/`ref_082` (same soft/blurry orange sunset used for "Brutalist Form" and "Pastel Wall"). In addition, 55/120 images are `< 3840 px` long edge (min `1920×1440`), 120/120 are `< 1.5 MB` (`121 KB–590 KB`), 0/120 are portrait aspect ratio, and 120/120 carry `REPLACE_WITH_CLEARED_LICENSE`.
- **Acceptance Criteria:**
  - Per-image audit sheet lists current dimensions, byte size, `source_seed`, perceptual duplicate cluster ID, visual category match, and replacement/licensing status for all 120 entries.
  - All replacement masters pass `tools/validate_reference_library.py` (`>= 3840 px`, `>= 1.5 MB`, `<= 50 MP`, unique SHA-256 **and** perceptual hash) with completed rights/creator/source metadata and LF-normalized CSV.
  - Existing assets are preserved until approved replacements are ready.

## TASK-007 — Image Loading, Caching & Deep-Zoom Reliability Audit
- **Priority:** P2
- **Status:** `TODO`
- **Owner:** Antigravity → ChatGPT (review)
- **Linked Audit Findings:** `AUD-014`, `AUD-028`, `AUD-029`, `AUD-030`, `AUD-031`, `AUD-032`
- **Description:** Fix confirmed image-loading defects in `MainActivity.java`: thumbnail `.override(dp(320), dp(220))` decoding ~6× too many pixels for `dp(128)×dp(92)` views, stale recycled `ImageView` on `resId == 0`, repeated `getResources().getIdentifier()` lookups in `getView()`, redundant `DiskCacheStrategy.RESOURCE` for bundled drawables, full-list `notifyDataSetChanged()` on single star tap, missing `SubsamplingScaleImageView` `recycle()` and error listener, and unverified WebP tile decoding via `BitmapRegionDecoder` on API 26–35.
- **Acceptance Criteria:**
  - Missing/corrupt image resources clear recycled views and fail gracefully with fallback/error state.
  - Glide override/cache settings match thumbnail dimensions (`dp(128), dp(92)` + `centerCrop()` + `DiskCacheStrategy.NONE` for local assets) and resource IDs are cached.
  - `SubsamplingScaleImageView` WebP tile decoding verified on target Android versions (or documented fallback), with `recycle()` on exit and error listener attached.
  - Cloud-master progressive loading design documented with zero 404 storms when bucket is empty.

## TASK-008 — Improve Reference Detail Screens, Lens Comparisons & Camera Guidance
- **Priority:** P2
- **Status:** `TODO`
- **Owner:** Antigravity + ChatGPT (photography & UX review)
- **Linked Audit Findings:** `AUD-017`, `AUD-033`, `AUD-036`
- **Description:** Externalise recipe/device data out of `MainActivity.java` and fix inaccurate recipe starting parameters identified in `TASK-001`: `Moon Detail` `wb=3600K`, identical Astro settings across 5 recipes, `Handheld Panning` `0.5s`, `High-Key B&W` `ev=-0.7` (all 6 B&W identical), `Night Portrait` defaulting to Tele, `Flash Snapshot` lacking flash guidance, and redundant `Architecture` ternary.
- **Acceptance Criteria:**
  - Each lens toggle clearly communicates focal length, aperture, and recommended trade-offs without misrepresenting the shared reference photo as a per-lens capture.
  - Recipe guidance covers lighting, composition, motion/tripod considerations, and WB rationale accurately per recipe.
  - Detail screen scrolls smoothly on small screens and honors font scaling.

## TASK-009 — UI Quality, Accessibility & Release-Readiness Polish
- **Priority:** P2
- **Status:** `TODO`
- **Owner:** Antigravity → ChatGPT (design/a11y review)
- **Linked Audit Findings:** `AUD-034`, `AUD-035`, `AUD-036`, `AUD-038`
- **Description:** Address Android 15 (`targetSdk 35`) edge-to-edge `WindowInsets` overlap, deprecated `statusBarColor`/`navigationBarColor`, mismatched accent colors (`#F6B868` in `themes.xml` vs `#40D2FF` in Java), touch targets `< 48 dp` (list star `30 dp`, chips `40 dp`, Open `42 dp`, back/detail star `44 dp`), missing `contentDescription` attributes, missing app icon (`res/mipmap-*`), missing release signing/R8/ProGuard config, portrait lock evaluation, account-deletion policy gap, and stale internal archive docs (`README.md` v0.8.1, `ROADMAP.md` v0.6 claims).
- **Acceptance Criteria:**
  - Key interactive controls meet `>= 48dp` touch target guidance and have meaningful content descriptions.
  - No text clipping or overlap with system bars on Android 15 (`targetSdk 35`) edge-to-edge layouts.
  - Accent palette aligned; app icon and release config prepared (no publishing until approved).
  - Internal archive docs align with verified app version and architecture.

## TASK-010 — Verify Live GitHub Protection & Free-Tier Supabase Setup (Owner Checklist)
- **Priority:** P1
- **Status:** `TODO`
- **Owner:** Repository Owner (with ChatGPT/Antigravity guidance)
- **Linked Audit Findings:** `AUD-024`
- **Description:** Confirm repository guardrails and free-tier cloud configuration without exposing secret values: consider enabling branch protection on `main` requiring PRs and the `Build ShotRecipe APK` check, verify `SUPABASE_PUBLISHABLE_KEY` is a publishable (not secret) key, and verify `supabase/schema.sql` RLS rules and Storage bucket state on the live free-tier project.
- **Acceptance Criteria:**
  - Branch protection status on `main` intentionally decided and documented in `PROJECT_STATUS.md`.
  - Live Supabase schema/bucket status confirmed (never paste secret keys into issues, PRs, or chat).

## TASK-011 — Fix Confirmed High-Impact App Logic & UI-State Bugs
- **Priority:** P0 (After `TASK-001` review)
- **Status:** `TODO`
- **Owner:** Antigravity → ChatGPT (review)
- **Linked Audit Findings:** `AUD-001`, `AUD-003`, `AUD-009`, `AUD-010`, `AUD-011`, `AUD-013`, `AUD-037`
- **Description:** Targeted bug-fix PR (keeping changes minimal and preserving assets) for the confirmed logic defects in `MainActivity.java`:
  1. `adaptShutter()` using `Math.max` instead of `Math.min` (slowing down 65/120 Telephoto and 102/120 Ultra-wide recipes).
  2. `whyText()` checking `iso <= 100` first (shadowing 76 fast-shutter and 3 tripod long-exposure recipes).
  3. `updateRecipeSetup()` leaving `inst` (`adaptNote`) stale and relying on fragile `LinearLayout` background scan.
  4. `onCreate()` reading hardcoded `"lens_override_0"` instead of `"lens_override_" + selectedDeviceIndex`.
  5. `home()` resetting visual filter chips, `"☆ Favorites"` label, and search box while keeping `selectedCategory`/`favoritesOnly` active.
  6. `lensButtonText()` / `adaptLens()` ignoring `Device.teleF` and `Device.uwF` for `Generic Android`.
  7. Remove dead `PEXELS_PHOTO_IDS` array, unused imports, and unused `library`/`lensButtonSub`/`lensSupported`/`apertureLabel` symbols (or defer pure cleanup if keeping diff strictly behavioral).
- **Acceptance Criteria:**
  - Unit tests prove `adaptShutter()` preserves tripod long exposures and never slows handheld fast shutters, and `whyText()` never labels `>= 2s` shots as handheld.
  - Switching lens updates both settings grid and `"How to get the look"` text via direct view references.
  - Returning from recipe detail restores consistent filter/favorites/search UI state.
  - `Generic Android` displays its configured `70mm`/`14mm` focal lengths.
  - CI build and unit tests pass; no image assets or unrelated files modified.
