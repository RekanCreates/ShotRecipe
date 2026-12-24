# PROJECT_STATUS.md — ShotRecipe

Last inspected: 2026-12-24 (against `main` commit `19de77371d4e74c40401c0bb15af5ff1e47fb8b2`).

This document separates **verified facts** observed directly from the repository, `ShotRecipe_v2_source.zip`, and GitHub Actions run #12 from **items that still need investigation**.

---

## Verified Repository Structure

Root of `RekanCreates/ShotRecipe` (default branch: `main`, public repository):

- `.github/workflows/build.yml` — active GitHub Actions build workflow.
- `ShotRecipe_v2_source.zip` — primary Android source archive (33,681,743 bytes; 164 entries; extracts to `ShotRecipe_v2/`).
- `ShotRecipe_v0.6_source.zip` — legacy archive (24,569,725 bytes; 132 entries; `versionName '0.6.0'`, `versionCode 6`, Glide only).
- Collaboration/tracking files added on branch `automation/agent-collaboration-setup`: `AGENTS.md`, `PROJECT_STATUS.md`, `ROADMAP.md`, `TASK_QUEUE.md`.
- No root `.gitignore`, no unpacked Android source tree, and no root `README.md` exist on `main`.
- Branch protection on `main` is currently **disabled** (`protected: false`).

### Verified Contents of `ShotRecipe_v2_source.zip`

- **Build config:** `settings.gradle`, `build.gradle` (AGP `8.6.1`), `gradle.properties` (`-Xmx2048m`, `android.useAndroidX=true`), `app/build.gradle`.
  - No Gradle Wrapper (`gradlew`, `gradle/wrapper/`) is included.
- **App identity & SDK targets (`app/build.gradle`):**
  - `namespace` / `applicationId`: `com.shotrecipe.app`
  - `versionName`: `'0.8.3'`
  - `versionCode`: `12`
  - `minSdk`: `26` | `compileSdk`: `35` | `targetSdk`: `35`
  - Java compatibility: `JavaVersion.VERSION_17`
  - `buildFeatures.buildConfig`: `true` (injects `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` from Gradle properties or env vars, defaulting to empty string `""`).
- **Dependencies:**
  - `com.github.bumptech.glide:glide:4.16.0`
  - `com.davemorrissey.labs:subsampling-scale-image-view:3.10.0`
- **Android manifest (`app/src/main/AndroidManifest.xml`):**
  - Permission: `android.permission.INTERNET`
  - `android:allowBackup="true"`, `android:supportsRtl="true"`, `android:label="ShotRecipe"`
  - Activities (both `android:screenOrientation="portrait"`): `.MainActivity` (exported launcher), `.AccountActivity`.
- **Java source files (4 files, 842 lines total):**
  - `MainActivity.java` (487 lines) — hardcoded dataset of 120 recipes across 20 categories (6 per category), 3 devices (`vivo X300`, `vivo X300 Pro`, `Generic Android`), list/detail UI built programmatically, local-first Glide thumbnails, `SubsamplingScaleImageView` detail view, lens override setup updates in place, favorites in `SharedPreferences` with optional cloud sync.
  - `AccountActivity.java` (243 lines) — offline, signed-out, and signed-in UI states.
  - `SupabaseService.java` (90 lines) — raw `HttpURLConnection` client for `/auth/v1/token?grant_type=password`, `/auth/v1/signup`, and `/rest/v1/favorites`.
  - `CloudConfig.java` (22 lines) — defines `REFERENCE_BUCKET = "reference-images"` and path helpers (`masters/*.jpg`, `previews/*.webp`, `thumbs/*.webp`).
- **Resources & assets:**
  - `app/src/main/res/values/colors.xml`, `themes.xml`.
  - `app/src/main/res/drawable-nodpi/`: **120** `.webp` files (`ref_001.webp`–`ref_120.webp`, ~33.61 MB total).
    - Verified by running `validate_references.py`: 120 manifest entries, all files present (>1000 bytes), 120 unique SHA-256 hashes (0 byte-identical duplicates).
    - Verified dimensions via Pillow: 65 images are `3840×2880` (long edge 3840 px); 55 images are below 3840 px long edge (minimum 1920 px; 15 are `1920×1440`, 14 are `3456×2592`). File sizes range from 121,632 B to 590,168 B.
- **Manifest & dataset alignment:**
  - `reference_manifest.csv`: 120 rows across 20 categories (6 per category).
  - Cross-check against `MainActivity.java`: **0** category/title mismatches across all 120 entries.
  - All 120 manifest rows currently carry `rights_status = REPLACE_WITH_CLEARED_LICENSE`, with empty `creator`, `source_url`, and `source_license` fields.
- **Supabase & tooling files:**
  - `supabase/schema.sql` (90 lines) — tables `public.profiles`, `public.favorites`, `public.saved_recipes`, `public.references` with RLS enabled and `updated_at` triggers.
  - `validate_references.py` (14 lines) — checks bundled manifest count, file presence, >1000 bytes, and SHA-256 uniqueness.
  - `tools/validate_reference_library.py` (32 lines) — master quality gate (`>= 3840 px` long edge, `>= 1.5 MB`, `<= 50 MP`).
  - `tools/prepare_reference_assets.py` (22 lines) — copies master unchanged and generates `preview.webp` (max 2400 px) and `thumb.webp` (max 720 px).
  - `tools/upload_to_supabase.sh` (22 lines) — uploads prepared files via `curl`.
- **Internal docs inside archive:** `README.md` (still titled v0.8.1), `ROADMAP.md`, `V0.8_STATUS.md`, `PERFORMANCE_V0.8.3.md`, `SUPABASE_SETUP.md`, `PHOTO_SOURCES.md`, `CHANGELOG_V0.7.md`, `CHANGELOG_V0.7.1.md`, `CHANGELOG_V0.8.md`, `masters/README.md`.
- **Unused nested workflow:** `.github/workflows/build-apk.yml` exists inside the ZIP archive and is ignored by GitHub Actions.
- **Secret scan (pattern check on extracted v2 text files):** No hardcoded `supabase.co` URLs, JWT-shaped tokens, `sb_secret_`, or `service_role` keys were found.

---

## Verified Build Process & Current Status

- **Workflow:** `.github/workflows/build.yml` (`Build ShotRecipe APK`).
- **Build steps:**
  1. Checks out repo.
  2. Extracts `ShotRecipe_v2_source.zip` into `build_src/` and checks `build.gradle`, `app/build.gradle`, and `settings.gradle`.
  3. Sets up Temurin Java 17 (`actions/setup-java@v6`), Android SDK (`android-actions/setup-android@v4`), `platforms;android-35` + `build-tools;35.0.0`, and Gradle `8.10.2` (`gradle/actions/setup-gradle@v6`).
  4. Runs `gradle :app:assembleDebug --stacktrace` inside `build_src/ShotRecipe_v2` with `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` injected from GitHub Actions secrets.
  5. Uploads `build_src/ShotRecipe_v2/app/build/outputs/apk/debug/app-debug.apk` as artifact `shotrecipe-debug-apk`.
- **Repository secrets configured (names verified only; values not inspected):**
  - `SUPABASE_URL`
  - `SUPABASE_PUBLISHABLE_KEY`
- **Most recent recorded build on `main`:**
  - **Run #12** (`38320331503`, `2026-10-12T23:05:59Z`) for commit `19de773` (`Improve ShotRecipe performance and account UI v0.8.3`) — **SUCCESS** (~1m 8s total; Gradle build 19s).
  - Artifact: `shotrecipe-debug-apk` (35,398,777 bytes, expires `2027-01-10T23:05:59Z`).
  - Recent history: #11 succeeded (`8262021`), #10 failed (`068efe1`), #9 succeeded (`b419ffa`), #8 succeeded (`ffb9680`), #7 failed (`30c8778`).
- **Warnings observed in Run #12 logs:**
  - `MainActivity.java uses or overrides a deprecated API.`
  - `sdkmanager` deprecation notice on runner.
  - `Gradle 8.10.2 is out of date`.
  - `Node.js 20 is deprecated` warning for `actions/upload-artifact@v4` (forced onto Node.js 24).
- **Local VM build check (this setup pass):** Attempted `gradle :app:assembleDebug --no-daemon --stacktrace` in an isolated scratch copy outside the repo (VM has Java 21.0.13, Gradle 8.8, Android SDK 35 — different from CI's Java 17 and Gradle 8.10.2). Failed after 2m 22s due to Maven Central returning `HTTP 429 Too Many Requests` for `com.google.code.findbugs:jsr305:3.0.2` (not an app source error). CI verification is triggered by the draft PR's GitHub Actions run.

---

## Existing Tests

- **Android unit tests (`app/src/test/`):** None.
- **Android instrumentation/UI tests (`app/src/androidTest/`):** None.
- **Asset/data checks:** `validate_references.py` exists inside the archive and passes locally (`Validated 120 references and 120 unique images.`), but it is **not** wired into `.github/workflows/build.yml`.
- **Android Lint / release build checks:** Not configured in `.github/workflows/build.yml`.

---

## Verified Limitations & Discrepancies

1. **ZIP-based source storage:** Storing code inside `ShotRecipe_v2_source.zip` prevents readable git diffs, inline PR review comments, and standard tooling checks.
2. **No root `.gitignore`:** Local extractions (`build_src/`), Gradle caches, or generated APKs could be accidentally committed.
3. **Storage bucket/path mismatch across archive files:**
   - `CloudConfig.java`, `SUPABASE_SETUP.md`, and `supabase/schema.sql` specify bucket `reference-images` with `masters/ref_001.jpg`, `previews/ref_001.webp`, `thumbs/ref_001.webp`.
   - `tools/upload_to_supabase.sh` targets bucket `reference-masters` with path `references/$id/$base` and uses a Termux shebang (`#!/data/data/com.termux/files/usr/bin/bash`).
   - `reference_manifest.csv` lists `references/ref_001/master.jpg`, `references/ref_001/preview.webp`, `references/ref_001/thumb.webp`.
4. **Cloud master loading is intentionally inactive:** `MainActivity.loadLocalImage` and `MainActivity.loadZoomReference` load bundled `res/drawable-nodpi` assets only, pending a populated production catalog.
5. **Development/placeholder imagery:** Archive docs (`README.md`, `PHOTO_SOURCES.md`) state bundled assets are placeholders for prototype testing; all 120 manifest rows require license clearance, and 55/120 are under 3840 px long edge (all 120 are under the 1.5 MB master gate).
6. **Favorites sync overwrite risk:** `MainActivity.syncFavoritesFromCloud` sets `fav_<image>` to `ids.contains(rr.image)`, overwriting local-only favorites added offline once signed in.
7. **Auth token storage & lifecycle:** `SupabaseService` saves `sb_access_token` and `sb_refresh_token` in plain `SharedPreferences` (with `android:allowBackup="true"`) and never implements token refresh using `sb_refresh_token`.
8. **Hardcoded catalog in UI code:** Recipes and devices are hardcoded in `MainActivity.java` rather than loaded from structured JSON/CSV/database records.
9. **Single reference image per recipe:** Switching Ultra-wide / Main / Telephoto updates shooting settings text only; it does not display per-lens captures (explicitly labelled in the UI).
10. **No release pipeline:** No release signing config, ProGuard/R8 rules, app icon resources (none seen under `res/mipmap*`), privacy policy, or terms in the archive.
11. **Duplicate unused workflow:** `ShotRecipe_v2/.github/workflows/build-apk.yml` inside the archive is unused and drifts from root `.github/workflows/build.yml`.
12. **Stale internal docs:** `README.md` inside the archive is still titled `v0.8.1`, while `app/build.gradle` is `v0.8.3`.
13. **No branch protection on `main`:** Accidental direct pushes/merges are not currently blocked by GitHub branch protection rules.

---

## Needs Investigation / Not Yet Verified

- **Live Supabase project state:** Whether `supabase/schema.sql` is applied, whether `reference-images` bucket exists or holds any objects, Auth confirmation configuration, and real RLS enforcement tests.
- **Secret validity:** Confirming (without exposing values) that `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` refer to the intended active free-tier project and use a **publishable** key rather than a secret key.
- **Runtime behavior on devices:** Startup speed, scrolling smoothness, zoom/pan memory behavior, offline/online transitions, and `AccountActivity` edge cases on real Android hardware (`vivo X300`, `vivo X300 Pro`, generic devices).
- **Full line-by-line code audit:** Detailed review of `MainActivity.java` recipe generation rules (`makeRecipe`), `AccountActivity.java` validation/error handling, and confirming the exact deprecated API flagged by javac in Run #12 (suspected `onBackPressed()`).
- **Visual & photography review:** Human quality and category-accuracy review of all 120 bundled images (only metadata, existence, dimensions, sizes, and SHA-256 uniqueness were checked).
- **Historical CI failures:** Root causes of Run #7 and Run #10 were not inspected in this setup pass.
- **Legacy archive disposition:** Confirm whether `ShotRecipe_v0.6_source.zip` should remain in the repo or be moved/archived outside the default branch.
- **APK installation & signing check:** Whether the APK built in Run #12 installs and launches cleanly on target Android versions (26–35).
